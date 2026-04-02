# Tmux Cheatsheet

Prefix key: `Ctrl-a` (rebound from default `Ctrl-b`)

---

## Sessions

- `tmux new -s name` — Create a new named session
- `tmux ls` — List sessions
- `tmux attach -t name` — Attach to a session
- `tmux kill-session -t name` — Kill a session
- `prefix d` — Detach from current session
- `prefix s` — List and switch sessions
- `prefix $` — Rename current session
- `prefix f` — Open tmux-sessionizer

## Windows

Windows are numbered starting at 1 (not 0). Closing a window renumbers the rest automatically.

- `prefix c` — Create new window
- `prefix ,` — Rename current window
- `prefix &` — Close current window (confirm)
- `prefix n` — Next window
- `prefix p` — Previous window
- `prefix 1-9` — Switch to window by number
- `prefix w` — Window overview / picker
- `prefix l` — Toggle to last active window

## Panes

Panes are numbered starting at 1.

### Create

- `prefix %` — Split horizontally (left/right)
- `prefix "` — Split vertically (top/bottom)

### Navigate (vim-style)

- `prefix h` — Move left
- `prefix j` — Move down
- `prefix k` — Move up
- `prefix l` — Move right

With the vim-tmux-navigator plugin, you can also use `Ctrl-h/j/k/l` to move seamlessly between tmux panes and Neovim splits without the prefix.

### Resize (repeatable)

- `prefix H` — Shrink left by 5
- `prefix J` — Shrink down by 5
- `prefix K` — Grow up by 5
- `prefix L` — Grow right by 5

These are repeatable — press prefix once, then tap the key multiple times.

### Other Pane Commands

- `prefix x` — Close current pane (confirm)
- `prefix z` — Toggle pane zoom (fullscreen)
- `prefix !` — Convert pane to its own window
- `prefix q` — Show pane numbers (type number to jump)
- `prefix {` — Swap pane left
- `prefix }` — Swap pane right
- `prefix Space` — Cycle through pane layouts

## Copy Mode (vi keys)

Enter copy mode with `prefix [`, then use vi motions to navigate.

- `v` — Begin selection
- `y` — Copy selection and exit copy mode
- `q` — Exit copy mode without copying
- `/` — Search forward
- `?` — Search backward
- `n` / `N` — Next / previous search match

Standard vi navigation works in copy mode: `h/j/k/l`, `w/b`, `Ctrl-u/d`, `g/G`, etc.

## Mouse

Mouse is enabled. You can:

- Click a pane to focus it
- Drag pane borders to resize
- Scroll to enter copy mode
- Click window names in the status bar to switch

## Plugins

- **tmux-resurrect** — Save/restore sessions across restarts
  - `prefix Ctrl-s` — Save session
  - `prefix Ctrl-r` — Restore session
- **tmux-continuum** — Auto-saves every 15 minutes, auto-restores on tmux start
- **vim-tmux-navigator** — Seamless `Ctrl-h/j/k/l` navigation between tmux and Neovim
- **tmux-cpu** — CPU usage in status bar
- **catppuccin/tmux** — Mocha theme with status modules (app, cpu, session, uptime, battery)

### TPM (Tmux Plugin Manager)

- `prefix I` — Install plugins
- `prefix U` — Update plugins
- `prefix Alt-u` — Uninstall removed plugins

## Config

- `prefix r` — Reload config (`~/.tmux.conf`)

## Useful Extras

- `tmux kill-server` — Kill tmux and all sessions
- `tmux source-file ~/.tmux.conf` — Reload config from shell
- `prefix :` — Open tmux command prompt
- `prefix t` — Show clock
- `prefix ?` — List all keybindings
