---
description: Commit staged changes, or stage all changes when nothing is staged
---

# Commit

Create a commit from the current worktree changes.

**Input**: Optionally provide `/commit <type> <ticket> <reason>`. These are positional arguments; quote a multiword reason. Type and ticket are optional.

## Workflow

1. **Stage changes**: Run `git diff --cached --quiet`. If no files are staged, run `git add .` to stage all modified and untracked files. If files are already staged, commit only those.

2. **Analyze staged changes**: Run `git diff --cached` to inspect only the staged files. Determine the primary change type from the diff unless an explicit type was provided in the invocation. Omit the scope unless the user or reliable context explicitly provides one; do not infer it from the changed files.

3. **Generate and commit**: Load the `commit` skill and follow its message format, ticket rules, and behavior. Apply any invocation type and ticket shown below. When ticket details are accessible, inspect them for the motivation behind the change. Follow the rationale section below when deciding whether to include a body. Commit without confirmation.

4. **Report**: Display the commit hash and summary. Do not push.

---

### Invocation details

Type override: $1
Ticket: $2

### User-provided rationale (optional)

$3
