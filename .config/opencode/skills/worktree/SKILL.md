---
name: worktree
description: >
  Create, enter, and remove git worktrees in the
  ~/Programming/.worktrees/REPO/NAME layout, where NAME is the branch without
  its ai/ and type prefixes. Use whenever the user asks for a worktree or a
  separate checkout of a branch, or wants to work on a branch without
  disturbing the current one. Copies untracked devenv files (devenv.nix,
  devenv.lock, devenv.yaml, .envrc) so the dev environment works in the new
  worktree, copies untracked openspec/ when it exists, and copies untracked
  .agents/skills when it exists.
---

# Worktree

Worktrees live at:

```
~/Programming/.worktrees/<repo>/<name>
```

`<repo>` is the name of the main checkout, not the current directory. `<name>` is the branch with its `ai/` and `<type>/` prefixes stripped, so `ai/feat/proj-123-login` and `feat/proj-123-login` both become `proj-123-login`. The directory is flat. The branch itself keeps its full name.

## Do not use `worktree_create`

The `worktree_create` tool ignores this layout and does not copy devenv files. Use the git commands below.

## Creating a worktree

1. Find the main checkout and repo name. The session may not start inside the repo. It often starts in `~/Programming`, which is not a repository. So set `src` to a path inside the repo before anything else:
   - If the current directory is inside the repo, use `.`.
   - Otherwise, use the repo the user names, usually `~/Programming/<repo>`. If you can't tell which repo they mean, ask.

   Then resolve the main checkout from `src`. This works whether `src` is the main checkout or one of its worktrees:

   ```sh
   main="$(dirname "$(git -C "$src" rev-parse --path-format=absolute --git-common-dir)")"
   repo="$(basename "$main")"
   ```

2. Name the branch with the `branch` skill, then strip its prefixes to get the destination:

   ```sh
   name="${branch#ai/}"
   name="${name#*/}"
   dest="$HOME/Programming/.worktrees/$repo/$name"
   ```

   Stop if `$dest` already exists. Two branches that differ only in type, such as `feat/login` and `fix/login`, map to the same directory. Tell the user about the collision instead of picking another path.

3. Create the worktree from the main checkout:
   - New branch: `git -C "$main" worktree add -b "$branch" "$dest" [<start-point>]`
   - Existing branch: `git -C "$main" worktree add "$dest" "$branch"`

   Use the start point the user gives. Otherwise git branches from the main checkout's HEAD. Git creates the parent directories itself.

4. Copy the untracked devenv files, `openspec/`, and `.agents/skills`. Tracked files already arrived with the checkout, so skip them. `cp -n` and `cp -Rn` never overwrite, so any tracked content already in the checkout stays as it is:

   ```sh
   for f in devenv.nix devenv.lock devenv.yaml .envrc; do
     [ -f "$main/$f" ] || continue
     git -C "$main" ls-files --error-unmatch -- "$f" >/dev/null 2>&1 && continue
     cp -n "$main/$f" "$dest/$f"
   done
   if [ -d "$main/openspec" ]; then
     cp -Rn "$main/openspec" "$dest/"
   fi
   if [ -d "$main/.agents/skills" ]; then
     mkdir -p "$dest/.agents"
     cp -Rn "$main/.agents/skills" "$dest/.agents/"
   fi
   ```

   The devenv files are untracked because the global gitignore ignores them in these repos. `openspec/` and `.agents/skills` are copied the same way when present. Without these steps, the worktree has no environment, openspec context, or project agent skills.

5. Trust the copied configuration. The user already trusts the main checkout's copies, and direnv and devenv approve per path:

   ```sh
   cd "$dest"
   [ -f .envrc ] && direnv allow .
   [ -f devenv.nix ] && devenv allow
   ```

6. Check that the environment builds. The first run can take minutes, so run it in the background if it exceeds the shell timeout:

   ```sh
   cd "$dest" && devenv shell -- true
   ```

   If this fails, use the `devenv` skill to troubleshoot.

7. Move the session into the new worktree with `opencode.session.move`, passing `directory: "$dest"`, only when it is the one worktree this session is working in and the work will continue there. Finish steps 4 to 6 first, because the move takes effect at the next safe boundary.

   Do not move the session if it is actively working in more than one worktree, whether you just created them or they already existed, for example one per subagent for parallel work. A session lives in one directory, so moving it to one worktree would make paths in the others easy to get wrong. Stay where you are, work in each worktree by its absolute path, and give each worktree's path to the agent that works in it.

8. Report the path, the branch, which devenv files, `openspec/`, and `.agents/skills` were copied, and which were skipped because they were tracked or missing.

## Removing a worktree

Resolve `$main` as in step 1, using the worktree's own path as `src`. Then run the removal against the main checkout, from any directory:

```sh
git -C "$main" worktree remove "$dest"
```

The copied devenv files and `.devenv/` are ignored, so removal succeeds without `--force`. If git refuses because of modified or untracked files, list them for the user and stop. Use `--force` only after the user confirms. Do not delete the branch unless the user asks.
