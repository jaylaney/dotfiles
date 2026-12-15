# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a personal dotfiles repository for macOS development environment configuration. It manages shell configurations (zsh primary, bash legacy), editor setup (Neovim), terminal (Ghostty), tool configs (git, gh, tmux, opencode, codex), and scripts installed to `~/.local/bin`.

**Repository Structure:**
```
/
├── dotfiles/           # Actual configuration files
│   ├── bash_profile
│   ├── bashrc
│   ├── profile
│   ├── zshrc
│   ├── zprofile
│   ├── tmux.conf
│   ├── claude/        # Claude Code settings, commands, and hooks
│   │   ├── CLAUDE.md  # User-level instructions (symlinked to ~/.claude/CLAUDE.md)
│   │   ├── commands/  # /commit, /push, /cleanup, /codex-review, /machine-audit, /spec-review
│   │   ├── hooks/     # Worktree lifecycle hooks (symlinked to ~/.claude/hooks)
│   │   └── statusline-command.sh  # Status line: cwd, git branch, worktree name
│   ├── codex/         # Codex CLI config
│   │   └── AGENTS.md  # User-level Codex guidance (symlinked to ~/.codex/AGENTS.md)
│   ├── config/        # Application configs (nvim, ghostty, git, gh, opencode)
│   └── local/bin/     # Scripts symlinked into ~/.local/bin
├── install.sh         # Installation script
├── tests/             # Stub-based tests for scripts
├── docs/              # Design specs and implementation plans
├── AGENTS.md          # Agent-neutral repository guidance
├── CLAUDE.md          # This documentation
├── LICENSE            # MIT license
├── README.md          # Repository readme
└── .gitignore         # Git ignore rules
```

## Architecture

### Shell Configuration
- **zshrc**: Primary shell configuration (zsh is the active shell)
  - Starship prompt (`starship init zsh`)
  - Homebrew initialization via `/opt/homebrew/bin/brew shellenv`
  - `EDITOR`/`VISUAL` set to nvim; emacs-style key bindings (`bindkey -e`)
  - Homebrew Ruby (keg-only) and gem binaries added to PATH — no version manager
  - Shell completions initialized via compinit
  - PATH additions: `~/.local/bin`

- **bash_profile**: Bash login shell configuration (bash is not the primary shell)
  - Legacy PATH entries (~/bin, /usr/local), Homebrew Ruby block
  - Custom PS1 with git branch

- **bashrc**: Bash runtime configuration
  - JAVA_HOME via `/usr/libexec/java_home`, set only when a JDK is installed

- **profile**: Generic shell profile (fallback for POSIX-compliant shells), currently empty

- **zprofile**: Currently empty (Homebrew shellenv lives in zshrc)

### Neovim Configuration (`dotfiles/config/nvim/`)
- **Plugin Manager**: Neovim's built-in `vim.pack` (Neovim 0.12+). Each plugin file in `lua/plugins/` calls `vim.pack.add` and is required from init.lua. The lockfile `nvim-pack-lock.json` is tracked and symlinked; vim.pack writes through the symlink, so `vim.pack.update()` dirties the repo — commit it deliberately
- **Leader Key**: Space (`<leader>` = ` `)
- **Local Leader**: Backslash (`<localleader>` = `\`)
- **Plugin Structure**: Modular - plugins defined in `lua/plugins/*.lua`
- **Key Plugin**: nvim-tree (file explorer with `<C-h/j/k/l>` and `<A-h/j/k/l>` window navigation)
- netrw is disabled in favor of nvim-tree

### Terminal Configuration
- **Ghostty** terminal emulator configured at `dotfiles/config/ghostty/config`
- Option key mapped as Alt key for better keybinding support

## Key Environment Variables & Paths

- Homebrew: `/opt/homebrew` (Apple Silicon)
- Ruby: Homebrew keg-only Ruby at `/opt/homebrew/opt/ruby` (no version manager)
- Java: Uses macOS `java_home` utility (bashrc, only when a JDK is installed)
- Prompt: Starship (initialized in zshrc)

## Scripts

- `update-all`: Runs `claude update`, `brew upgrade`, `brew cleanup`, and `npm update -g`, continuing past failures and printing a ✓/✗ summary

## File Installation/Deployment

Use the `install.sh` script for non-destructive symlinking:

```bash
./install.sh                    # Show help (no arguments)
./install.sh --help             # Show help message
./install.sh $HOME              # Install to $HOME with interactive prompts
./install.sh /path              # Install to custom directory
./install.sh --dry-run          # Preview changes without making them
./install.sh --dry-run /path    # Dry run to custom directory
```

**How it works:**
- Reads configuration files from the `dotfiles/` subdirectory
- Files in root of dotfiles/ are prefixed with a dot (e.g., `dotfiles/zshrc` → `~/.zshrc`)
- Files in subdirectories maintain structure (e.g., `dotfiles/config/nvim/init.lua` → `~/.config/nvim/init.lua`)
- Automatically creates necessary parent directories
- Symlinks already pointing to the correct location are left as-is
- Auto-skips: `.git`, `.DS_Store`, `README.md`, `CLAUDE.md`, `install.sh`
- After the install pass, scans the managed directories for symlinks pointing into the repo whose source is gone and prompts [r]emove / [s]kip / [q]uit (`--dry-run` reports only)

**Interactive conflict resolution:**
When a file/symlink conflict is detected (not in --dry-run mode), you'll be prompted with:
- **[s]kip** - Leave the existing file/symlink as-is and continue
- **[d]iff** - Show unified diff between existing and new file, then re-prompt
- **[o]verwrite** - Backup existing file (with timestamp) and create new symlink
- **[q]uit** - Exit the installation immediately

Backups are created with format: `filename.backup.YYYYMMDD_HHMMSS`

## Notes

- `.DS_Store` files are gitignored
- `claude/settings.json` is symlinked like every other config. Claude Code writes settings changes (`/model`, `/config`, theme) straight through the symlink, so toggling a setting in the TUI dirties the repo working tree — commit or revert it deliberately.
