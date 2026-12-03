---
description: Clean up code - remove debug artifacts, format, sort imports, fix lint issues
---

# Clean

Clean the specified files or directories without changing behavior.

**Input**: Optionally specify files or directories after `/clean`. If omitted, clean files changed relative to `HEAD` plus untracked files, found with `git diff --name-only HEAD` and `git ls-files --others --exclude-standard`.

## Cleanup Pipeline

1. **Remove debug code**: Strip console.log, debugger statements, and temporary debugging artifacts added for investigation. Do not remove commented-out code on your own. Before removing any commented-out block, stop and ask the user for approval. For each block, explain what the commented code does (its purpose, the behavior it would add or replace, and why it may be commented out), and name the file and line range. Remove only the blocks the user approves.

2. **Format**: Run the project's formatter if one is configured (e.g., `prettier`, `rustfmt`, `gofmt`, `black`, `shfmt`). If none is available, leave formatting unchanged.

3. **Optimize imports**: Sort, group, and remove unused imports. Use absolute paths where the project convention dictates.

4. **Fix lint issues**: Run the project's linter with auto-fix if available. Report any issues that need manual attention.

5. **Type validation**: Run the project's type checker if available. Fix only obvious type issues; report the rest.

6. **Tidy comments**: Remove redundant or obvious comments and rewrite unclear ones. Do not add new doc comments or documentation.

## Guardrails

- Never change program behavior. If a cleanup would alter behavior, skip it and report it.
- Stay within the files in scope. Do not edit other files.
- Do not stage, commit, or push.

## Report

Summarize files processed, actions taken, and any issues requiring manual intervention, including any commented-out blocks that were not removed.
