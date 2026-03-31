# mdtext

A terminal-based Markdown editor with Vim-style keybindings and live preview.

## Features

- Vim-style editing: Normal / Insert / Visual modes, Leader key, count prefix
- Text objects: `diw`, `ci"`, `dap` and more
- Search & replace: `/pattern` search, `:%s/old/new/g` global substitute
- Real-time Markdown preview with image rendering
- Built-in file tree with create / rename / delete
- Embedded terminal (lazygit by default)
- Bilingual UI (Chinese / English), 25+ configurable theme colors
- Auto-save

## Installation

```bash
yay -S mdtext-bin
```


## Usage

```bash
mdtext              # Launch editor
mdtext file.md      # Open a file
mdtext -p file.md   # Fullscreen preview mode
```

[中文文档](docs/README_CN.md)

## Key Reference

### Modes

| Key | Description |
|-----|-------------|
| `i` / `I` / `a` / `A` | Enter insert mode (line start / first non-blank / after cursor / line end) |
| `o` / `O` | Open new line below / above |
| `v` / `V` | Visual mode |
| `Esc` | Return to normal mode |

### Motion

| Key | Description |
|-----|-------------|
| `h` `j` `k` `l` | Left / down / up / right |
| `w` `b` `e` | Next word / previous word / end of word |
| `0` `^` `$` | Line start / first non-blank / line end |
| `gg` `G` | File start / file end |
| `{` `}` | Previous paragraph / next paragraph |
| `f{c}` `F{c}` | Find character forward / backward |
| `Ctrl+u` `Ctrl+d` | Half page up / half page down |
| `Ctrl+b` `Ctrl+f` | Page up / page down |
| `zh` `zl` | Horizontal scroll |
| `3j` `5w` `10l` | Count prefix: repeat N times |

### Editing

| Key | Description |
|-----|-------------|
| `x` | Delete character under cursor |
| `dd` | Delete entire line (`3dd` deletes 3 lines) |
| `dw` `db` `d$` | Delete word / delete word backward / delete to line end |
| `D` | Same as `d$` |
| `cc` `cw` `c$` | Change entire line / change word / change to line end |
| `C` / `S` | Same as `c$` / `cc` |
| `s` | Delete character and enter insert mode |
| `r{c}` | Replace character |
| `~` | Toggle case (`3~` toggles 3 characters) |
| `J` | Join with next line |
| `u` | Undo |

### Text Objects

| Key | Description |
|-----|-------------|
| `diw` / `daw` | Delete inner / outer word |
| `ciw` / `caw` | Change inner / outer word |
| `yiw` / `yaw` | Yank inner / outer word |
| `di"` / `da"` | Delete inner / outer double quotes |
| `di'` / `da'` | Delete inner / outer single quotes |
| `di(` / `da(` / `dib` / `dab` | Delete inner / outer parentheses |
| `di[` / `da[` | Delete inner / outer brackets |
| `di{` / `da{` / `diB` / `daB` | Delete inner / outer curly braces |
| `dip` / `dap` | Delete inner / outer paragraph |

### Yank & Paste

| Key | Description |
|-----|-------------|
| `yy` | Yank current line (`3yy` yanks 3 lines) |
| `p` / `P` | Paste after / before cursor (`3p` pastes 3 times) |

### Search & Replace

| Key | Description |
|-----|-------------|
| `/pattern` | Search |
| `n` / `N` | Next / previous match |
| `Esc` | Clear search highlights |
| `:%s/old/new/` | Replace first match per line |
| `:%s/old/new/g` | Replace all matches |

### Command Mode

| Command | Description |
|---------|-------------|
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Force quit |
| `:30` | Jump to line 30 |

### Leader Key (Space)

| Key | Description |
|-----|-------------|
| `<leader>e` | Toggle file tree |
| `<leader>s` | Open settings panel |
| `<leader>pr` | Toggle side preview |
| `<leader>pf` | Toggle fullscreen preview |
| `<leader>gg` | Open embedded terminal (lazygit) |
| `<leader>qq` | Force quit |

### Panel Navigation

| Key | Description |
|-----|-------------|
| `Ctrl+h` | Focus panel to the left |
| `Ctrl+l` | Focus panel to the right |
| `Ctrl+w` | Save file |
| `Ctrl+s` | Save file |

## File Tree

| Key | Description |
|-----|-------------|
| `j` / `k` | Navigate up / down |
| `l` / Enter | Expand/collapse directory, open file |
| `h` | Collapse directory |
| `d` | Delete file/directory (with confirmation) |
| `r` | Rename |
| `a` | Create new file/directory |
| `g` / `G` | Jump to top / bottom |

## Preview Panel

- Standard Markdown syntax rendering
- Image display (requires a capable terminal such as Kitty or WezTerm)
- Synchronized scrolling between editor and preview
- Fullscreen preview: scroll with `j`/`k`/`d`/`u`/`gg`/`G`/`Space`/`b`

## Configuration

Config file: `~/.config/mdtext/config.toml`, auto-created on first run.

- **Editor**: Tab width, line numbers, word wrap, scroll offset, auto-save interval
- **Preview**: Max image height, image search path, sync scroll
- **Appearance**: 25+ theme colors (borders, cursor, syntax highlighting, code blocks, etc.)
- **Terminal popup**: Size, default command
- **Language**: Chinese / English

