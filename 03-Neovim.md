# Neovim Cheatsheet

Leader key: `Space`

Config location: `~/.config/nvim/`

---

## General

- `<leader>w` — Save file
- `<leader>q` — Quit
- `<leader>Q` — Quit all
- `<Esc>` — Clear search highlight

## Navigation

### Splits

- `Ctrl-h` — Move to left split
- `Ctrl-j` — Move to split below
- `Ctrl-k` — Move to split above
- `Ctrl-l` — Move to right split

These also work seamlessly with tmux panes via vim-tmux-navigator.

### Resize Splits

- `Ctrl-Up` — Increase height
- `Ctrl-Down` — Decrease height
- `Ctrl-Left` — Decrease width
- `Ctrl-Right` — Increase width

### Scrolling

- `Ctrl-d` — Scroll down (cursor stays centered)
- `Ctrl-u` — Scroll up (cursor stays centered)
- `n` / `N` — Next / previous search match (centered)

## Buffers

- `Shift-h` — Previous buffer
- `Shift-l` — Next buffer
- `<leader>bd` — Delete buffer

## Visual Mode

- `<` / `>` — Indent left / right (stays in visual mode)
- `J` / `K` — Move selected lines down / up

## Diagnostics

- `<leader>xe` — Show diagnostic error
- `[d` — Previous diagnostic
- `]d` — Next diagnostic

## File Explorer (nvim-tree)

- `<leader>e` — Toggle file explorer
- `<leader>E` — Reveal current file in explorer

The explorer opens as a 35-char wide left sidebar with git integration.

## Telescope (Fuzzy Finder)

- `<leader>ff` — Find files (includes hidden)
- `<leader>fg` — Live grep
- `<leader>fb` — Open buffers
- `<leader>fh` — Help tags
- `<leader>fr` — Recent files
- `<leader>fs` — Symbols

## LSP

### Navigation

- `gd` — Go to definition
- `gD` — Go to declaration
- `gr` — References
- `gi` — Implementation
- `K` — Hover documentation

### Actions

- `<leader>rn` — Rename symbol
- `<leader>ca` — Code action
- `<leader>lf` — Format file

### Installed Servers

lua_ls, ts_ls, pyright, gopls, rust_analyzer, html, cssls, tailwindcss

All managed via Mason — run `:Mason` to view/install servers.

## Completion (nvim-cmp)

- `Ctrl-k` — Previous item
- `Ctrl-j` — Next item
- `Ctrl-Space` — Trigger completion
- `Tab` — Expand snippet or jump to next placeholder
- `Enter` — Confirm selection

Sources: LSP, LuaSnip (with friendly-snippets), buffer, path.

## Git

### Gitsigns (Hunk Actions)

- `]h` — Next hunk
- `[h` — Previous hunk
- `<leader>gs` — Stage hunk
- `<leader>gr` — Reset hunk
- `<leader>gS` — Stage entire buffer
- `<leader>gu` — Undo stage hunk
- `<leader>gp` — Preview hunk inline
- `<leader>gb` — Blame current line
- `<leader>gd` — Diff this file

### LazyGit

- `<leader>gg` — Open LazyGit in a floating window

## Debugging (DAP)

### Breakpoints

- `<leader>db` — Toggle breakpoint
- `<leader>dB` — Set conditional breakpoint

### Execution

- `<leader>dc` — Continue / start
- `<leader>di` — Step into
- `<leader>do` — Step over
- `<leader>dO` — Step out
- `<leader>dr` — Open REPL
- `<leader>du` — Toggle DAP UI

Adapters configured for Python (`python3`) and Go.

## Treesitter

Auto-installed parsers: lua, javascript, typescript, tsx, python, go, rust, html, css, json, yaml, markdown, bash.

### Text Objects

- `af` / `if` — Around / inside function
- `ac` / `ic` — Around / inside class

## Which-Key Groups

Press `<leader>` and wait to see all available mappings. Groups:

- `<leader>f` — Find (Telescope)
- `<leader>g` — Git
- `<leader>l` — LSP
- `<leader>d` — Debug
- `<leader>b` — Buffer

## UI & Appearance

- **Colorscheme** — Catppuccin Mocha (with transparency)
- **Status line** — Lualine (shows git branch, diagnostics)
- **Which-key** — Shows available keybindings after pressing leader

## Plugin Manager (lazy.nvim)

- `:Lazy` — Open plugin manager UI
- `:Lazy sync` — Install, update, and clean plugins
- `:Lazy update` — Update all plugins
- `:Lazy check` — Check for plugin updates

## Useful Extras

- `:Mason` — Open LSP/tool installer
- `:checkhealth` — Run health checks
- `q` — Close help, man, checkhealth, lazy, and mason windows
- Cursor position is restored when reopening files
- Trailing whitespace is auto-removed on save
- Yank briefly highlights the copied text
