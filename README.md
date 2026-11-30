# dotfiles

Personal macOS dotfiles managed with [Homebrew](https://brew.sh/) and a generated `Brewfile`.

## Contents

- `Brewfile` — macOS applications, command-line tools, and VS Code extensions to install.
- `auto_update.sh` — refreshes the `Brewfile`, commits changes, and pushes them to `main`.

## Requirements

- macOS
- Git
- Bash

Homebrew is installed automatically by `auto_update.sh` if it is not already available.

## Installation

Clone the repository to `~/.dotfiles`, then install everything listed in the Brewfile:

```bash
git clone https://github.com/filipemarquesmenezes/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
brew bundle
```

To update packages and applications manually:

```bash
brew update
brew upgrade
brew bundle cleanup
```

## Refreshing the Brewfile

Run:

```bash
~/.dotfiles/auto_update.sh
```

The script:

1. Requires the repository to be on the `main` branch.
2. Installs Homebrew when missing.
3. Rebuilds `Brewfile` from the installed packages, casks, and VS Code extensions.
4. Commits `Brewfile` changes automatically.
5. Pushes unpublished commits to `origin/main`.

> [!NOTE]
> The script assumes this repository is installed at `~/.dotfiles` and that Git is configured for the remote repository.
