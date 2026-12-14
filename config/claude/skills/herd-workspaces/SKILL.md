---
name: herd-workspaces
description: "Mandatory before the first file change in a project Laravel Herd serves. Creates an isolated Herd workspace (own git branch, own .test domain, own cloned database) so parallel agents and branches never share a checkout. Use whenever an agent is about to edit, create or delete files, run migrations, or install dependencies in a Herd site."
---

# Herd workspaces

Several agents work on the same Herd sites at the same time. If two of them edit the main checkout, they overwrite each other's files, switch branches under each other and run migrations against the same database. Every change therefore happens in its own Herd workspace: a copy-on-write copy of the site on its own branch, served at its own `.test` domain, with its own database.

## When this applies

Apply it when all of these hold:

1. The Herd MCP tools (`mcp__herd__*`) are available.
2. The current project is a site Herd serves. Check with `mcp__herd__site` action `info`. If it errors or the path is not a Herd site, this skill does not apply.
3. You are about to change something: edit, create or delete a file, run a migration, install or update a dependency, or commit.

Reading code, answering questions, reviewing a diff and running read-only commands happen in the main checkout. No workspace is needed for those.

## Already in a workspace?

Before creating one, check whether the current directory already is a workspace. `site info` and `workspaces` action `list` show the site's workspaces and their paths. If your working directory is one of them, keep working there. Never create a workspace from inside another workspace.

If the user explicitly asks you to work in the main checkout, do that and skip this skill for the session.

## Creating the workspace

Call `mcp__herd__workspaces` with:

- `action`: `create`
- `name`: a short kebab case name describing the change, such as `fix-delivery-costs` or `add-mailchimp-sync`. It becomes both the branch and the domain, so keep it lowercase without slashes.
- `database`: `clone`, so migrations and test data stay out of every other branch.
- `local`: `true` only when the work must build on unpushed commits from the main checkout. Otherwise leave it out so the workspace starts from the last pushed state.

The result gives the workspace's name, path, URL, branch and database. Tell the user that path, URL and branch in one line.

## Working in the workspace

From this point the workspace path is the project root for everything:

- Pass absolute paths inside the workspace to Read, Edit and Write. Never touch a file under the main checkout's path.
- Prefix shell commands with `cd <workspace path> &&` (tests, artisan, composer, npm, git). A plain `cd` may not persist when the workspace lies outside the session's working directories.
- Pass the workspace path as `site` to Herd tools (`site`, `logs`, `insights`, `mail`, `processes`) and use the workspace URL, not the main site's, in the browser.
- Start long running processes such as Vite or a queue worker through `mcp__herd__processes` for the workspace, not for the main site.

## Subagents

Subagents inherit the main checkout as their working directory, not your workspace. When you dispatch one that changes files:

- Give it the workspace path and tell it to work only there, following the rules above.
- When several subagents change files in parallel, give each its own workspace. Two agents in one workspace step on each other just like two agents in the main checkout.

Read-only subagents (search, review, research) can stay in the main checkout.

## Finishing

- Commit on the workspace branch. Push and open a pull request only when the user asks.
- Do not use the `merge` action unless the user asks. It merges into the site's local base branch without a pull request.
- Do not delete the workspace unless the user asks. `delete` discards uncommitted changes and drops its cloned database. The branch remains in the repository.
- When the work is done, tell the user the workspace name so they can clean it up later with `workspaces` action `delete`.
