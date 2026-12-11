---
name: pr
description: >
  Pull request title and description conventions. Use whenever creating or
  updating a pull request, including when the user asks to open a PR, when
  finishing a change, or when the /pr command is run. Covers repo-specific PR
  templates and instructions that override these defaults, the title format,
  summary and body, ticket references, and draft behavior.
---

Write pull requests in this format unless the repo defines its own (see Repo guidance):

```
[<ticket>] <type>: <description of what changed>

<what changed and why>

<footers>
```

## Repo guidance

- Repo-defined PR rules override this skill. Use these defaults only where the repo is silent.
- Read the repo's `AGENTS.md`, `CLAUDE.md`, and `CONTRIBUTING.md`, plus any `AGENTS.md` or `CLAUDE.md` under the changed paths. Look for a PR section: title format, target branch, draft default, work item rules, approval steps, and required sections such as flags, screenshots, or traces.
- Follow any guide those files link, and any path named in a template's comments. When files disagree, prefer the most specific: linked guide, then template, then instruction file.
- Find the template by checking these paths directly, case-insensitively, without a recursive `**/` glob: `.azuredevops/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.forgejo/PULL_REQUEST_TEMPLATE.md`, `pull_request_template.md` in the root, `docs/pull_request_template.md`. Use the path the repo names if it names one.
- With a template, keep its headings and order, fill every section, delete conditional sections that do not apply, strip its `<!-- -->` instruction comments, and check checklist items only when verified.
- Without a template, use the default body below.

## Title

- Format: `[<ticket>] <type>: <description>`, describing what the whole PR changes, in imperative mood.
- Use lowercase for the type and description. The ticket keeps its tracker form.
- Use the `commit` skill's types. If the user names a type, use it instead of inferring one.
- Omit the scope.
- Omit the `[<ticket>] ` prefix, including the brackets, when there is no ticket.
- Keep it no longer than 80 characters.
- Add `!` before the colon only when the user says the change is breaking.
- With a single commit, start from its subject.

## Ticket

- Include a ticket only when one is clearly present in the user's request, the branch name, or a `Refs` footer shared by all the commits. Do not guess.
- Ticket forms follow the `commit` skill: Azure DevOps numbers as `#<num>`, Jira keys in uppercase. Branch names carry them lowercased, so convert back: `ado-1234` becomes `#1234`, `proj-123` becomes `PROJ-123`.
- Reference only the primary ticket with its `#` or key. Mention any others in plain text without `#`.
- Record it as a `Refs: <ticket>` footer at the end of the body, unless the template has a place for it.
- When there is no ticket, omit the footer.

## Summary and body

- Every summary, whatever the template calls it (Summary, Purpose, Overview), states what changed and why. The why is the problem solved or the goal served, not a restatement of the diff. Lead with it.
- Take the why from the ticket, commit bodies, and the user's rationale. If none explain it, ask instead of guessing.
- Write for a reviewer who has only the PR. Do not restate the diff, list every file, or narrate mechanical changes.
- Default body:

  ```
  ## Summary

  <what changed and why, 2–3 sentences, leading with the motivation>

  ## Changes

  - <what changed, grouped by behavior rather than by file>

  ## Testing

  - <how it was verified, or how a reviewer can verify it>
  ```

- Call out any feature flag or minimum version needed to test.
- Mention breaking changes only when the user says so or a repo rule requires it. Do not infer them from the diff.
- Never invent test results.
- Respect the host's and the repo's description length limit. Image links count toward it, so measure the body and trim prose to fit.

## Updating

- Fetch the current description first, because an update replaces it wholesale.
- Carry every image or attachment link (`![...](...)`) and its caption forward verbatim.

## Behavior

- Show the full drafted title and body, with the base branch, and get approval before creating or updating. If the repo requires a different approval gate, use it.
- Create the PR as a draft unless the repo says otherwise.
- Do not run build, check, lint, or test commands to create the PR, except template checklist commands the user approves.
- Never push.
