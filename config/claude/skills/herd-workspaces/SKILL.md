---
name: herd-workspaces
description: "Mandatory before the first file change in a project Laravel Herd serves. Isolates the change from the main checkout: a plain git worktree when the database stays untouched, or a Herd workspace with its own cloned database when the work changes the database. Use whenever an agent is about to edit, create or delete files, run migrations, or install dependencies in a Herd site."
---

# Herd workspaces

Several agents work on the same Herd sites at the same time. If two of them edit the main checkout, they overwrite each other's files, switch branches under each other and run migrations against the same database. Every change therefore happens in its own isolated checkout on its own branch.

Disk space is limited, so pick the lightest isolation that is safe:

- **Git worktree** (the default). Used when the work leaves the database alone. It shares the site's database and needs no Herd workspace.
- **Herd workspace with a cloned database**. Used only when the work changes the database: adding or changing migrations, altering the schema, seeding, or bulk writing data.

## When this applies

Apply it when all of these hold:

1. The current project is a site Herd serves. Check with `mcp__herd__site` action `info`, or `herd links` and the parked paths when the Herd MCP tools are unavailable. If the path is not a Herd site, this skill does not apply.
2. You are about to change something: edit, create or delete a file, run a migration, install or update a dependency, or commit.

Reading code, answering questions, reviewing a diff and running read-only commands happen in the main checkout. No isolation is needed for those.

## Already isolated?

Before creating anything, check whether the current directory already is a worktree or workspace. `git worktree list` shows every worktree of the repository (Herd workspaces included), and `mcp__herd__workspaces` action `list` shows Herd workspaces. If your working directory is one of them, keep working there. Never create a worktree or workspace from inside another one.

If the user explicitly asks you to work in the main checkout, do that and skip this skill for the session.

## Choosing

Decide before the first change:

- Will the work add or change a migration, alter the schema, seed, or bulk write data? Create a Herd workspace with a cloned database.
- Otherwise, create a git worktree.

Do not clone a database just in case. If database changes turn up later, see "Database changes turn up later" below.

## Creating a git worktree

Pick a short kebab case `name` describing the change, such as `fix-delivery-costs`. It becomes the branch name. Place the worktree next to the main checkout as `<site>-<name>`, where `<site>` is the main checkout's directory name.

```bash
cd <main checkout> \
  && git fetch origin \
  && git worktree add -b <name> ../<site>-<name> origin/<default branch>
```

Start from the main checkout's current `HEAD` instead of `origin/<default branch>` only when the work must build on unpushed local commits.

Then make it runnable. Untracked files are not part of a worktree, so copy them over:

```bash
cd <worktree> \
  && cp <main checkout>/.env .env \
  && cp -cR <main checkout>/vendor vendor \
  && composer install \
  && cp -cR <main checkout>/node_modules node_modules \
  && npm install
```

- `cp -c` makes APFS clones, which take no extra disk space until a file changes. Always use it for `vendor` and `node_modules`.
- Never symlink `vendor`. Composer's autoloader resolves paths from its own real location, so a symlinked `vendor` silently loads classes from the main checkout.
- Skip `node_modules` and `npm install` when the work touches no frontend code. Skip any directory the main checkout does not have.
- Run `npm run build` only when you need compiled assets.

Tell the user the worktree path and branch in one line.

### Serving the worktree

A worktree in a Herd parked directory (such as `~/Herd`) is served automatically at `<site>-<name>.test`. Elsewhere it is not served. Run `herd link <site>-<name>` inside it only when you need the app in a browser, and set `APP_URL` in its `.env` to match.

## Creating a Herd workspace (database changes only)

Call `mcp__herd__workspaces` with:

- `action`: `create`
- `name`: a short kebab case name describing the change. It becomes both the branch and the domain, so keep it lowercase without slashes.
- `database`: `clone`.
- `local`: `true` only when the work must build on unpushed commits from the main checkout. Otherwise leave it out so the workspace starts from the last pushed state.

The result gives the workspace's name, path, URL, branch and database. Tell the user that path, URL and branch in one line.

If the Herd MCP tools are unavailable, tell the user and ask how to proceed. Never run database changes against the shared database instead.

## Working against the shared database

A git worktree writes to the same database as the main site and every other worktree. While in one:

- Never run `migrate`, `migrate:fresh`, `migrate:rollback`, `db:wipe` or anything else that changes the schema.
- Do not seed or bulk write data. Reading data and normal use of the app are fine.
- Tests are fine as long as they use their own test database (the usual setup). Check `phpunit.xml` or `.env.testing` if unsure.

## Database changes turn up later

If you discover midway that the work needs a database change, do not run it against the shared database. Commit what you have on the worktree branch, create a Herd workspace with `database`: `clone`, cherry pick that commit into it and continue there. Tell the user the old worktree can be removed.

## Working in the worktree or workspace

From this point its path is the project root for everything:

- Pass absolute paths inside it to Read, Edit and Write. Never touch a file under the main checkout's path.
- Prefix shell commands with `cd <path> &&` (tests, artisan, composer, npm, git). A plain `cd` may not persist when the path lies outside the session's working directories.
- For a Herd workspace, pass its path as `site` to Herd tools (`site`, `logs`, `insights`, `mail`, `processes`), use its URL in the browser, and start long running processes such as Vite or a queue worker through `mcp__herd__processes` for the workspace.

## Subagents

Subagents inherit the main checkout as their working directory, not your worktree. When you dispatch one that changes files:

- Give it the path and tell it to work only there, following the rules above.
- When several subagents change files in parallel, give each its own worktree (or workspace, when it changes the database). Two agents in one checkout step on each other just like two agents in the main checkout.

Read-only subagents (search, review, research) can stay in the main checkout.

## Finishing

- Commit on the branch. Push and open a pull request only when the user asks.
- Do not merge into the base branch unless the user asks. For a Herd workspace that includes its `merge` action, which merges without a pull request.
- Do not remove anything unless the user asks. The branch remains in the repository either way.
- When the work is done, tell the user how to clean up:
  - Worktree: `git worktree remove <path>` from the main checkout (it refuses when there are uncommitted changes), plus `herd unlink` inside it first if you linked it.
  - Herd workspace: `mcp__herd__workspaces` action `delete`, which discards uncommitted changes and drops its cloned database.
