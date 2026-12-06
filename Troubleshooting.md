Errors a missing or wrong prerequisite gives, and their fixes.

## Git and Bash

- **`'git' is not recognized`** or **`git: command not found`.** See [Install Git](Install-Git), then open a new terminal.

## GitHub CLI

- **`gh: command not found`.** See [Install the GitHub CLI](Install-GitHub-CLI).
- **`HTTP 401` or `To get started with GitHub CLI, please run: gh auth login`.** Sign in ([Sign in](Install-GitHub-CLI#sign-in)).

## Python

- **`'python' is not recognized`** or **`command not found`.** See [Install Python](Install-Python). On macOS and Linux, use `python3`.
- **`SyntaxError` when running `evergreen.py`.** The Python is older than 3.9. Check `python --version`.

## Hooks

- **The session-start hook prints nothing.** That is normal when no unit is due. Run `python scripts/evergreen.py audit` to see the table.
- **`sh: not found` or the hook fails on Windows.** The hooks need Git Bash ([Install Git](Install-Git)). If your hooks run through PowerShell, point the hook at `scripts/evergreen-hook.ps1` (example inside that file).
- **Edits do not show up after `pull`.** The agent keeps a cached copy: update the marketplace, then uninstall and install the plugin again (see the README's Install section).
