---
name: commit
description: >
  Git commit message conventions. Use whenever creating a git commit, including
  when the user asks to commit, when finishing a change, or when the /commit
  command is run. Covers the subject format, commit types, scope, body
  wrapping, breaking changes, and footers such as ticket references.
---

Write commit messages in this format:

```
<type>[(<scope>)][!]: <description of what changed>

<why the change was made>

<footers>
```

## Subject

- Format: `<type>[(<scope>)][!]: <description>`, describing what changed, in imperative mood.
- Use lowercase for the entire subject, including the type, scope, and description.
- Keep it no longer than 80 characters.
- Use the types in the table below.
- Add `!` before the colon only for breaking changes (see Breaking changes).

## Scope

- Optional. Include a scope only when one section of the codebase clearly applies, written as a lowercase noun in parentheses, for example `feat(parser): ...` or `fix(api): ...`.
- Omit the scope when no section clearly applies. Do not guess.
- Never put a ticket in the scope. Tickets go in a footer.

## Body

- Include a body for `feat` and `fix` commits: 2–3 normally capitalized sentences explaining why the change was made.
- Omit the body for `style` commits, except for footers if they apply.
- For other types, include a body when it helps explain why.
- `git commit` does not wrap text. Insert line breaks manually so each line is no longer than 80 characters. Footer lines follow the same limit.

## Footers

- Put footers after the body, separated from it by one blank line.
- Each footer is a token, then `: ` or ` #`, then a value, for example `Refs: #1234`.
- Use `-` in place of spaces in tokens, for example `Reviewed-by`. The exception is `BREAKING CHANGE`.
- Order: `BREAKING CHANGE` first, then `Refs`.

## Ticket

- Include a ticket only when one is clearly present in the user's request or the branch name.
- Ticket IDs can come from any tracker. Azure DevOps numbers are written `#<num>`, for example `#1234`. Jira keys are written in uppercase, for example `PROJ-123`.
- Record the ticket as a `Refs` footer: `Refs: #1234` or `Refs: PROJ-123`.
- When there is no ticket, omit the footer.

## Breaking changes

- Mark a breaking change with both of these, because they do different jobs:
  - A `!` before the colon in the subject: `feat(api)!: ...`. It flags the break where people scan, in `git log --oneline` and in PR titles built from the subject.
  - A `BREAKING CHANGE: <what broke>` footer that describes what broke for consumers, for example `BREAKING CHANGE: the config key "extends" is now required`. The subject has no room to say what consumers must change, and the footer does.
- Use neither marker on a change that isn't breaking. Conventional Commits tooling reads them to bump the major version and write changelog warnings, so a false marker causes a needless major release and alarms consumers.
- Mark a change as breaking only when the user says so. Do not infer it from the diff.

## Types

| Type     | When to use                                             |
| -------- | ------------------------------------------------------- |
| feat     | A new feature                                           |
| fix      | A bug fix                                               |
| docs     | Documentation changes                                   |
| style    | Formatting, whitespace (no code logic change)           |
| refactor | Code change that neither fixes a bug nor adds a feature |
| perf     | Performance improvement                                 |
| test     | Adding or updating tests                                |
| chore    | Maintenance, tooling, dependencies, config              |
| wip      | Work in progress (not ready for review)                 |

If the user names a type, use it instead of inferring one.

## Behavior

- Commit with the subject, body, and footers (for example, `git commit -m "<subject>" -m "<body>" -m "<footers>"`) without asking for confirmation.
- Do not run build, check, lint, or test commands to make the commit.
- Never push.
