# Toolbox

A collection of personal utility scripts and tools.

## Setup

Set `TOOLBOX_DIR` to the directory where you cloned this repository, then add its `bin/` directory to your PATH in your shell configuration file (for example, `~/.zshrc` or `~/.bashrc`):

```bash
TOOLBOX_DIR="/absolute/path/to/toolbox"
export PATH="$TOOLBOX_DIR/bin:$PATH"
```

Restart your shell or reload its configuration file to apply the change.

## Available Tools

### gpg-warmup
Warms up the GPG cache by attempting to clearsign a test message. Useful for ensuring GPG is ready before batch operations.

**Usage**: `gpg-warmup`

### nfd2nfc
Recursively normalizes file and directory names from NFD to NFC. This is useful for recomposing Korean filenames that macOS may store with decomposed characters.

**Usage**: `nfd2nfc <directory> [--dry-run]`

Use `--dry-run` to preview the names that would change without renaming them.

## Adding New Tools

1. Create your script in `bin/`
2. Make it executable: `chmod +x bin/<script-name>`
3. Use appropriate shebang (e.g., `#!/usr/bin/env bash`)
4. Update this README with usage instructions

## License

This project is licensed under the [MIT License](LICENSE).
