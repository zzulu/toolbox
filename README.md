# Toolbox

A collection of personal utility scripts and tools.

## Setup

Add the `bin/` directory to your PATH:

```bash
# Add to ~/.zshrc
export PATH="$HOME/Codes/toolbox/bin:$PATH"

# Reload shell
source ~/.zshrc
```

## Available Tools

### gpg-warmup
Warms up the GPG cache by attempting to clearsign a test message. Useful for ensuring GPG is ready before batch operations.

**Usage**: `gpg-warmup`

## Adding New Tools

1. Create your script in `bin/`
2. Make it executable: `chmod +x bin/<script-name>`
3. Use appropriate shebang (e.g., `#!/usr/bin/env bash`)
4. Update this README with usage instructions
