# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a personal toolbox repository containing utility scripts and tools. Scripts are standalone executables stored in the `bin/` directory.

## Current Tools

### gpg-warmup
A bash script that warms up the GPG cache by attempting to clearsign a test message. Useful for ensuring GPG is ready before batch operations.

**Usage**: `bin/gpg-warmup` or `gpg-warmup` (if bin/ is in PATH)

## Working with Scripts

### Adding New Tools
- Place new scripts in the `bin/` directory
- Make scripts executable: `chmod +x bin/<script-name>`
- Use appropriate shebangs (e.g., `#!/usr/bin/env bash`, `#!/usr/bin/env python3`)
- Follow the existing pattern: simple, focused utilities

### PATH Setup
To run scripts from anywhere without the `bin/` prefix, add this to your `~/.zshrc`:
```bash
export PATH="$HOME/Codes/toolbox/bin:$PATH"
```
Then reload: `source ~/.zshrc`

### Script Conventions
- Use `set -euo pipefail` for bash scripts to fail fast
- Provide clear error messages with >&2 for stderr
- Exit with appropriate status codes (0 for success, non-zero for errors)
- Use emoji for user-facing output (✅ for success, ❌ for errors) as seen in existing scripts

## Testing
Scripts are simple enough that testing is done manually. Run the script to verify it works as expected.
