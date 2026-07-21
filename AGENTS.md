# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, etc.) working in this repository. `CLAUDE.md` is a symlink to this file — edit only this one.

## Repository Overview

A personal toolbox of standalone utility scripts, stored in `bin/`. For the tool inventory, setup instructions, and usage, see [README.md](README.md) — don't duplicate that here.

## Conventions When Adding or Editing Scripts

- Place new scripts in `bin/`, make them executable (`chmod +x`), and use an appropriate shebang (`#!/usr/bin/env bash`, `#!/usr/bin/env python3`, etc.)
- Keep scripts simple and focused on a single utility
- Bash scripts: use `set -euo pipefail` to fail fast
- Print clear error messages to stderr (`>&2`); exit non-zero on failure
- Use emoji for user-facing output (✅ success, ❌ error), matching existing scripts
- Update README.md's tool list whenever you add, rename, or remove a script

## Testing

Scripts are simple enough that testing is manual — run the script and verify the output.
