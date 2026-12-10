
# Neovim Configuration

Personal Neovim configuration built on [LazyVim](https://www.lazyvim.org/), focused on a clean UI, productivity, and a modern development experience.

## Requirements

- [Neovim](https://neovim.io/) >= 0.11.2 (built with LuaJIT)
- [Git](https://git-scm.com/) >= 2.19.0
- [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads) for icons and UI rendering
- [Tree-sitter CLI](https://github.com/tree-sitter/tree-sitter) and a C compiler
- [curl](https://curl.se/) for blink.cmp

### Optional Tools

Used by specific plugins:

- [fzf](https://github.com/junegunn/fzf) >= 0.25.1 – Fuzzy finding
- [ripgrep](https://github.com/BurntSushi/ripgrep) – Live grep
- [fd](https://github.com/sharkdp/fd) – File searching

## Terminal

Uses [iTerm2](https://iterm2.com/) on macOS, with true color and undercurl support. See [here](https://github.com/vespxr/custom-terminal) for setup.

## Plugins

Plugin management is handled by [lazy.nvim](https://github.com/folke/lazy.nvim), with [LazyVim](https://github.com/LazyVim/LazyVim) as the foundation.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/nvim-config.git ~/.config/nvim
```

Start Neovim:

```bash
nvim
```

LazyVim will automatically install the plugins on first launch.

## Documentation

- [Neovim](https://neovim.io/doc/)
- [LazyVim](https://www.lazyvim.org/)
- [lazy.nvim](https://github.com/folke/lazy.nvim)
