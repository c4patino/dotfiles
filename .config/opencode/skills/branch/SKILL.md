---
name: branch
description: Git branch naming conventions. Use whenever creating a git branch, including when the user asks to create, name, or switch to a new branch, or when starting work that needs one. Covers the <type>/<ticket>-<description> format, the allowed types, AI agent branches, description rules, and ticket references.
---

Name branches in this format:

```
<type>/<ticket>-<description>
```

Agent branches add one level in front:

```
<agent>/<type>/<ticket>-<description>
```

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

Branches created by an AI coding agent get the agent as the first level, then the type:

| Agent   | Prefix    |
| ------- | --------- |
| Any     | `ai/`     |
| Claude  | `claude/` |
| Codex   | `codex/`  |
| Copilot | `copilot/`|
| Cursor  | `cursor/` |

- Use `ai/` when the agent has no dedicated prefix.
- Use an agent prefix only when the user asks for it or the repo's conventions call for it. Otherwise use the plain `<type>/...` form.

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

| Branch                                  | Valid | Why                                  |
| --------------------------------------- | ----- | ------------------------------------ |
| `feat/add-login-page`                   | yes   | New feature, no ticket               |
| `feat/proj-123-add-login-page`          | yes   | New feature with ticket              |
| `fix/ado-1234-header-bug`               | yes   | Bug fix with ticket                  |
| `hotfix/security-patch`                 | yes   | Urgent fix                           |
| `release/v1.2.0`                        | yes   | Release with version                 |
| `chore/update-dependencies`             | yes   | Non-code task                        |
| `claude/feat/add-login-page`            | yes   | Claude agent branch                  |
| `copilot/fix/proj-123-header-bug`       | yes   | Copilot agent branch with ticket     |
| `feature/add-login-page`                | no    | Use `feat`                           |
| `bugfix/header-bug`                     | no    | Use `fix`                            |
| `claude/add-login-page`                 | no    | Agent branch missing its type        |
| `feat/PROJ-123-add-login-page`          | no    | Uppercase ticket                     |
| `feat/-add-login-page`                  | no    | Leading hyphen left by an empty ticket |
| `feat/new--login`                       | no    | Consecutive hyphens                  |
| `feat/new-login-`                       | no    | Trailing hyphen                      |
| `release/v1.-2.0`                       | no    | Hyphen next to a dot                 |
| `fix/header bug`                        | no    | Space                                |
| `fix/header_bug`                        | no    | Underscore                           |
| `unknown/some-task`                     | no    | Type not in the list                 |

## Validation

Check a proposed name against this regex before creating the branch:

```
^(?:main|master|develop|(?:(?:feat|fix|hotfix|release|chore)|(?:ai|claude|codex|copilot|cursor)/(?:feat|fix|hotfix|release|chore))/[a-z0-9]+(?:\.[a-z0-9]+)*(?:-[a-z0-9]+(?:\.[a-z0-9]+)*)*)$
```

Note that this regex is not the upstream Conventional Branch spec. It has no `feature`/`bugfix` types and adds the agent level.

## Behavior

- When the user asks for a branch without a name, derive one from the task: pick the type, then a short lowercase description. Add the ticket only if one is known.
- If the user gives a name that does not conform, fix it to the nearest valid form and say what changed. Ask first if the change would alter a meaning the user chose.
- Create the branch with `git switch -c <name>` (or `git checkout -b <name>` if the repo uses it). Do not push unless asked.
- Do not rename existing branches unless the user asks.
