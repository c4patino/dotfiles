---
description: Create a draft pull request from the current branch, following the repo's PR rules
---

# PR

Create a pull request from the current branch.

**Input**: Optionally provide `/pr <base> <type> <ticket> <reason>`. These are positional arguments; quote a multiword reason, and pass `""` to skip one. All are optional.

## Workflow

1. **Resolve branches**: Run `git branch --show-current`. If it is `main`, `master`, `develop`, `dev`, `staging`, or the remote's default branch, warn and ask whether to continue. Resolve the head from `git rev-parse --abbrev-ref @{upstream}` without the remote prefix, because a worktree branch can track a differently named remote branch; fall back to the current branch. Confirm it is pushed with `git ls-remote --heads origin <head>`, and ask the user to push if not. Resolve the base:
   - the passed base, else the target branch the repo guidance names
   - else the base of an existing open PR for the head, read with the host's tool
   - else the remote default: `git symbolic-ref --short refs/remotes/origin/HEAD` without `origin/`
   - verify with `git rev-parse --verify origin/<base>`, and fetch or ask if it does not exist

2. **Gather context**: Load the `pr` skill and follow its Repo guidance to read the instruction files, template, and linked guides. Run `git log origin/<base>..HEAD --oneline` and `git diff origin/<base>..HEAD --stat`, and read the full diff where needed. When ticket details are accessible, inspect them for the motivation. Then run the template's checklist items:
   - a command in backticks: show it and run it only after the user approves; check the box if it exits 0, otherwise leave it unchecked and note the failure in the body
   - a question about the diff: check it only if the diff shows it holds
   - anything unverifiable, such as manual testing: ask the user

3. **Draft and confirm**: Follow the skill's title, ticket, and body rules, applying any invocation type and ticket shown below and treating the rationale as the why. If an open PR exists for the head, draft an update per the skill. Show the full title, body, and base, apply revisions, and re-show only what changed. Create nothing before approval.

4. **Create**: Detect the host from `git remote get-url origin` and create the PR as a draft, unless the repo guidance says otherwise, using the tool for that host (its CLI, or an MCP server if the repo guidance names one). Check the tool's `--help` or schema for how to mark a draft and set the head, base, and work items. Write the approved body to a file under `/tmp/opencode/` when the tool takes a body file, and never pass a multi-line body with `\n` escapes. If no tool is available, print the title and body for manual creation.

5. **Report**: Display the PR URL and that it is a draft for the user to publish. Do not push.

---

### Invocation details

Base branch: $1
Type override: $2
Ticket: $3

### User-provided rationale (optional)

$4
