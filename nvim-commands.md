# Neovim Commands (LazyVim)

A simple cheat sheet for everyday Neovim use with LazyVim.

## Leader Key

**Leader key:** `Space`

Most LazyVim shortcuts start with `Space`.

## Modes

| Key | Action |
|---|---|
| `Esc` | Return to Normal mode |
| `i` | Enter Insert mode |
| `a` | Insert after cursor |
| `v` | Enter Visual mode |
| `V` | Select entire lines |
| `Ctrl + v` | Enter Visual Block mode |

## Navigation

| Key | Action |
|---|---|
| `h` `j` `k` `l` | Left, down, up, right |
| `w` | Next word |
| `b` | Previous word |
| `e` | End of word |
| `0` | Beginning of line |
| `$` | End of line |
| `gg` | Beginning of file |
| `G` | End of file |
| `:{number}` | Go to line number |
| `Ctrl + d` | Scroll down |
| `Ctrl + u` | Scroll up |
| `Ctrl + o` | Jump to previous location |
| `Ctrl + i` | Jump to next location |

## Editing

| Key | Action |
|---|---|
| `i` | Insert before cursor |
| `a` | Insert after cursor |
| `o` | New line below |
| `O` | New line above |
| `x` | Delete character |
| `dd` | Delete line |
| `dw` | Delete word |
| `yy` | Copy line |
| `p` | Paste |
| `u` | Undo |
| `Ctrl + r` | Redo |
| `ciw` | Change word |
| `cc` | Change entire line |
| `cw` | Change from cursor to end of word |
| `.` | Repeat last change |

## Visual Mode

| Key | Action |
|---|---|
| `v` | Select characters |
| `V` | Select lines |
| `Ctrl + v` | Select rectangular blocks |
| `y` | Copy selection |
| `d` | Delete selection |
| `p` | Paste |
| `>` | Indent selection |
| `<` | Unindent selection |

## Search

| Key | Action |
|---|---|
| `/word` | Search for word |
| `n` | Next match |
| `N` | Previous match |
| `*` | Search word under cursor |
| `:noh` | Clear search highlighting |

## Save & Quit

| Command | Action |
|---|---|
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `:wa` | Save all files |
| `:qa` | Quit all windows |

## Files & Buffers

| Shortcut | Action |
|---|---|
| `Space Space` | Find files |
| `Space f f` | Find files |
| `Space f r` | Recent files |
| `Space f g` | Find Git files |
| `Space ,` | Switch buffers |
| `Space b b` | Switch buffers |
| `Space b d` | Delete buffer |
| `Shift + h` | Previous buffer |
| `Shift + l` | Next buffer |

## File Explorer (Neo-tree)

| Shortcut | Action |
|---|---|
| `Space e` | Toggle file explorer |
| `Enter` | Open file or directory |
| `a` | Add file or directory |
| `d` | Delete file or directory |
| `r` | Rename file or directory |
| `?` | Show explorer help |

## Search Across Files

| Shortcut | Action |
|---|---|
| `Space /` | Grep through project files |
| `Space s g` | Live grep |
| `Space s w` | Search word under cursor |
| `Space s b` | Search current buffer |
| `Space s h` | Search help pages |

## Windows & Splits

| Shortcut | Action |
|---|---|
| `Space -` | Split window horizontally |
| `Space \|` | Split window vertically |
| `Ctrl + h` | Move to left window |
| `Ctrl + j` | Move to lower window |
| `Ctrl + k` | Move to upper window |
| `Ctrl + l` | Move to right window |
| `Space w d` | Close current window |

## Terminal

| Shortcut | Action |
|---|---|
| `Space f t` | Open terminal |
| `Ctrl + \` then `Ctrl + n` | Switch from Terminal mode to Normal mode |
| `:terminal` | Open terminal manually |

## LazyVim & Plugins

| Command | Action |
|---|---|
| `:Lazy` | Open plugin manager |
| `:Lazy sync` | Install/update plugins |
| `:Lazy update` | Update plugins |
| `:Lazy clean` | Remove unused plugins |
| `:Mason` | Manage LSP servers, formatters and tools |
| `:checkhealth` | Check Neovim health |
| `:LazyExtras` | Browse LazyVim extras |

## Code Navigation & LSP

These shortcuts require a configured and attached language server.

| Shortcut | Action |
|---|---|
| `gd` | Go to definition |
| `gD` | Go to declaration |
| `gr` | Find references |
| `gI` | Go to implementation |
| `K` | Show documentation/hover information |
| `Space c a` | Code actions |
| `Space c r` | Rename symbol |
| `Space c d` | Line diagnostics |
| `]d` | Next diagnostic |
| `[d` | Previous diagnostic |

## Indentation

| Key | Action |
|---|---|
| `>>` | Indent line |
| `<<` | Unindent line |
| `==` | Auto-indent line |
| `gg=G` | Auto-indent entire file |

## Basic Workflow

### Open Neovim

```bash
nvim
