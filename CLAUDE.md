# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Repository Overview

**Name**: Ali-Hijazi (`galapaizan/ali-hijazi`)
**Current state**: Minimal placeholder repository. Contains only a README at this time.
**History**: Created November 2018; last updated February 2024.

## Repository Structure

```
Ali-Hijazi/
├── README.md    # Project title only ("Udontkno")
└── CLAUDE.md    # This file
```

There is currently no source code, no build tooling, no dependency manifests, and no test suite.

## Git Conventions

**Default branch**: `master`

**Feature/task branch naming** (observed pattern):
```
claude/<short-description>-<alphanumeric-id>
```
Example: `claude/add-claude-documentation-0HiXt`

**Commit style** (from history): Short, imperative-mood messages (e.g. `Update README.md`, `Initial commit`).

**Push command**:
```bash
git push -u origin <branch-name>
```

## Development Workflow

Since the repository has no build system, test framework, or package manager, the workflow is documentation-only at this stage:

1. Create or switch to a feature branch following the naming convention above.
2. Make changes and commit with a short descriptive message.
3. Push the branch to origin.

There are no build steps, linting checks, or tests to run before committing.

## For AI Assistants

When asked to add code or features to this repository:

- **Clarify the stack first.** The repository has no language or framework defined. Ask the user what language/framework they want before creating files.
- **Update README.md** to reflect any new purpose or structure you introduce.
- **Add appropriate tooling config** (package.json, pyproject.toml, etc.) when introducing a new language.
- **Do not assume** a testing framework, linter, or CI pipeline — none exist yet. Propose and confirm before adding.
- **Keep commits atomic and descriptive.** Follow the short imperative-mood style seen in the existing history.
- **Branch from `master`** unless the user specifies otherwise, and follow the `claude/<description>-<id>` naming pattern for Claude-initiated branches.

## Contributing

- No formal contribution process is defined.
- There are no code style rules, linters, or formatters configured.
- When this repository gains actual source code, update this file with the relevant stack details, build commands, test instructions, and coding conventions.
