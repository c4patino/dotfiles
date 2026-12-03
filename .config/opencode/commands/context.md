---
description: Analyze and understand the complete project context and structure
agent: plan
---

# Context

Analyze the project to understand its structure, purpose, technology stack, and current state.

**Input**: Optionally specify a focus area after `/context`, for example `/context auth`. When given, spend most of the analysis on that area and lead the report with it. When omitted, cover the whole project.

## Analysis Process

1. **Project discovery**: Read README, examine build configs (package.json, Cargo.toml, pyproject.toml, Gemfile, Makefile, CMakeLists.txt, etc.), and check for documentation files.

2. **Codebase structure**: Run `git ls-files | head -60` for a sample of the file layout. Then use glob and grep to examine the directories that matter, especially the focus area if one was given. Identify main directories and their purposes, and examine key config files.

3. **Tech stack detection**: Identify languages, frameworks, build tools, package manager, containerization (Dockerfile, compose.yml), and CI/CD setup.

4. **Current state**: Run `git status` and `git log --oneline -10`. Find open work with `git grep -nE 'TODO|FIXME'`. Check whether test directories or test config files exist.

## Report

Provide a concise summary covering:

- Project name and purpose
- Technology stack (language, framework, build tools, package manager)
- Directory structure overview, noting that the file layout is a sample
- Development workflow (setup, build, test, deploy)
- Recent activity and any obvious issues
- Focus area findings, first, if a focus area was given

## Behavior

- Read-only. Do not modify files.
