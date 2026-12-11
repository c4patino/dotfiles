---
name: devenv
description: >
  Run commands, tasks, tests, and services inside devenv projects, and
  troubleshoot environments that are missing, stale, or not activating. Use
  when a repo has devenv.nix, devenv.yaml, or an .envrc with `use devenv`, when
  a command needs the project's tools, when adding a package to a devenv
  project, or when devenv shell, direnv, or a worktree environment fails.
---

# devenv

A repo with `devenv.nix` defines its own toolchain. Run project commands in that environment, not with whatever is on the system PATH.

## Running commands

Your shell does not run the direnv or devenv hooks, so tools may be missing or be the wrong version. Wrap commands:

```sh
devenv shell -- pnpm test
devenv shell -- sh -c 'cd sub && make'
```

- Run from the repo root, where `devenv.nix` lives.
- Status lines such as `• Running devenv:enterShell` go to stderr. Stdout is only the command's output, so it is safe to parse. Keep stderr when something fails.
- The first run after a change can be slow while Nix evaluates. Later runs are fast.
- Check what the environment provides with `devenv shell -- which <tool>`.

## Tasks, tests, and processes

- Tasks defined in `devenv.nix` under `tasks.<name>`: `devenv tasks run <name>`. Find them by reading `devenv.nix`.
- Tests: `devenv test`. Runs the project's configured test entrypoint.
- Processes: `devenv up` blocks and runs a process manager. Start it in the background, not in the foreground, and stop it with `devenv down`.

## Finding packages and options

- `devenv search <term>` searches nixpkgs packages and devenv options.
- If the devenv MCP server is configured (`opencode.mcp.devenv`), use its `search_packages` and `search_options` tools instead.

## Changing the environment

- To add a package, language, or service, edit `devenv.nix` (`packages = [ pkgs.<name> ];`, `languages.<name>.enable = true;`, `services.<name>.enable = true;`). Then run `devenv shell -- true` to confirm it still evaluates.
- For new configuration or restructuring, use the official `devenv-setup` skill if it is installed.
- Do not edit `devenv.lock` by hand. `devenv update` or `devenv update <input>` changes pinned versions for everyone who uses the repo, so ask before running it.

## Git and worktrees

- The global gitignore ignores `devenv.nix`, `devenv.lock`, `devenv.yaml`, `.envrc`, and `.devenv/`. `git status` will not show changes to them, and `git add` skips them. Do not use `git add -f` unless the user asks you to commit these files.
- A worktree has its own copies of these files. An edit in a worktree does not reach the main checkout, and the reverse is also true. Mention this when you edit them in a worktree.

## Troubleshooting

1. Run `devenv shell -- true` and read the full stderr. Most failures show up here.
2. `.envrc` blocked by direnv: run `direnv allow .` in the repo root. For devenv auto-activation, run `devenv allow`.
3. Tool missing or wrong version: confirm it is absent with `devenv shell -- which <tool>`, then check that the package is in `devenv.nix`.
4. Evaluation errors: fix the Nix in `devenv.nix` or `devenv.yaml` first. Errors that point to `.devenv/` mean the cache is stale. Delete `.devenv/` and run again. It is a cache and rebuilds on the next run.
5. Disk space: `devenv gc` removes old shell generations. Run it only when the user asks.
