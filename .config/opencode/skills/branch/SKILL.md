---
name: branch
description: >
  Git branch naming conventions. Use whenever creating a git branch, including
  when the user asks to create, name, or switch to a new branch, or when
  starting work that needs one. Covers the type/ticket-description format,
  the allowed types, AI agent branches, description rules, and ticket
  references.
---

Name branches in this format:

```
<type>/<ticket>-<description>
```

Branches an agent creates for new work add `ai/` in front:

```
ai/<type>/<ticket>-<description>
```

Branches that were already in progress when the agent started (inherited branches) keep their existing name and get no `ai/` prefix.

Trunk branches (`main`, `master`, `develop`) take no prefix and are never renamed.

## Types

Use the types in the table below. Do not use `feature`, `bugfix`, or any other type.

| Type    | When to use                                |
| ------- | ------------------------------------------ |
| feat    | A new feature                              |
| fix     | A bug fix                                  |
| hotfix  | An urgent fix to production                |
| release | Preparing a release                        |
| chore   | Maintenance, tooling, dependencies, config |

If the user names a type, use it instead of inferring one.

## Agent branches

Every branch an AI coding agent creates for new work starts with `ai/`, then the type:

```
ai/feat/add-login-page
```

- Always use `ai/`, whatever the agent. Do not use agent-specific prefixes such as `claude/` or `copilot/`.
- Do not add `ai/` to a branch that was already in progress. Keep its name.

## Ticket

- Include a ticket only when one is in context (the conversation, the current task, or an existing branch) or the user provides one. A ticket is never required.
- When there is no ticket, omit it and the trailing hyphen: `feat/add-login-page`, not `feat/-add-login-page`.
- Write the ticket lowercased, the same way as the commit subject scope: `PROJ-123` becomes `proj-123`, and Azure DevOps `1234` is written `ado-1234`.
- The ticket goes first in the description, followed by a hyphen and the summary: `feat/proj-123-add-login-page`, `feat/ado-1234-add-login-page`.

## Description

- Use only lowercase letters (`a-z`), digits (`0-9`), hyphens (`-`) to separate words, and dots (`.`).
- Dots are for version numbers and similar, such as `release/v1.2.0` or `chore/upgrade-node-v20.11`.
- Do not use uppercase letters, underscores, spaces, or other special characters.
- Do not put two separators in a row (`--`, `..`, `-.`, `.-`).
- Do not start or end the description with a hyphen or a dot.
- Keep it short and descriptive, using a few words rather than a sentence.

## Examples

| Branch                         | Valid | Why                                    |
| ------------------------------ | ----- | -------------------------------------- |
| `feat/add-login-page`          | yes   | New feature, no ticket                 |
| `feat/proj-123-add-login-page` | yes   | New feature with ticket                |
| `fix/ado-1234-header-bug`      | yes   | Bug fix with ticket                    |
| `hotfix/security-patch`        | yes   | Urgent fix                             |
| `release/v1.2.0`               | yes   | Release with version                   |
| `chore/update-dependencies`    | yes   | Non-code task                          |
| `ai/feat/add-login-page`       | yes   | Agent branch                           |
| `ai/fix/proj-123-header-bug`   | yes   | Agent branch with ticket               |
| `feature/add-login-page`       | no    | Use `feat`                             |
| `bugfix/header-bug`            | no    | Use `fix`                              |
| `ai/add-login-page`            | no    | Agent branch missing its type          |
| `claude/feat/add-login-page`   | no    | Agent-specific prefix, use `ai/`       |
| `feat/PROJ-123-add-login-page` | no    | Uppercase ticket                       |
| `feat/-add-login-page`         | no    | Leading hyphen left by an empty ticket |
| `feat/new--login`              | no    | Consecutive hyphens                    |
| `feat/new-login-`              | no    | Trailing hyphen                        |
| `release/v1.-2.0`              | no    | Hyphen next to a dot                   |
| `fix/header bug`               | no    | Space                                  |
| `fix/header_bug`               | no    | Underscore                             |
| `unknown/some-task`            | no    | Type not in the list                   |

## Validation

Check a proposed name against this regex before creating the branch:

```
^(?:main|master|develop|(?:ai/)?(?:feat|fix|hotfix|release|chore)/[a-z0-9]+(?:\.[a-z0-9]+)*(?:-[a-z0-9]+(?:\.[a-z0-9]+)*)*)$
```

The regex accepts trunk branches, human branches (`<type>/...`), and agent branches (`ai/<type>/...`), so it also works for checking an existing branch. It cannot tell who created a branch. A branch you create for new work must still start with `ai/`, even though the regex would pass it without one.

This regex is not the upstream Conventional Branch spec. It has no `feature`/`bugfix` types.

## Behavior

- When the user asks for a branch without a name, derive one from the task: pick the type, then a short lowercase description. Add the ticket only if one is known.
- If the user gives a name that does not conform, fix it to the nearest valid form and say what changed. Ask first if the change would alter a meaning the user chose.
- Create the branch with `git switch -c <name>` (or `git checkout -b <name>` if the repo uses it). Do not push unless asked.
- If a branch is already in progress for the task, work on it. Do not create a new `ai/` branch for it.
- Do not rename existing branches unless the user asks.
