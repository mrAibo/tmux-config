# tmux-config

**English** | [Deutsch](README.de.md)

A user-friendly tmux configuration for day-to-day admin work: right-click menus, built-in help (F1), an informative status bar. All default tmux keys keep working.

Available in two languages (menus, help, status bar):

| File | Language |
|---|---|
| [`tmux.conf.en`](tmux.conf.en) | English |
| [`tmux.conf.de`](tmux.conf.de) | Deutsch |

## Installation

```bash
cp ~/.tmux.conf ~/.tmux.conf.bak 2>/dev/null   # back up an existing config
curl -fsSL https://raw.githubusercontent.com/mrAibo/tmux-config/main/tmux.conf.en -o ~/.tmux.conf
tmux kill-server; tmux                          # careful: ends all running sessions
```

The file must be installed as `~/.tmux.conf` (the F1 help reads it from there). tmux reads it only when the server starts; later changes are reloaded with **Prefix r**.

**Requirements:** tmux ≥ 3.2 for all features (tested with 3.3a and 3.4). From 2.4 the base config works; menus and the help popup are skipped.

## Features

| | |
|---|---|
| **Prefix** | `Ctrl+a` **and** `Ctrl+b` (press twice to send the key to the shell) |
| **Help** | `F1` – overview of all keys in a popup (`q` closes) |
| **Right-click in a pane** | Menu: copy word/line, paste, split, zoom, SYNC, mouse off |
| **Right-click on the status bar** | Menu: windows, sessions (choose/new/switch/detach), save output, logging, SSH in new pane |
| **Status bar** | Load, RAM, root disk, user@host; indicators PREFIX / SYNC / ZOOM / REC / COPY / MOUSE OFF |
| **Warnings** | Load yellow above CPU core count; root disk yellow from 80 %, red from 90 % |
| **Panes** | Title bar per pane (number, program, directory or ssh server) when split; inactive panes dimmed; red borders while SYNC is on |
| **Mouse** | Select pane, drag borders, scroll, click windows in the status bar |

Menus open on **release** of the right mouse button and stay open – this also works in terminals that send no mouse-motion events (e.g. Royal TS).

## Copy & paste with the Windows clipboard

With mouse support on, tmux receives every click, so the terminal's own right-click paste does not work. Press **Prefix m** (or right-click → *Mouse off*) to hand the mouse back to the terminal: select = copy, right-click = paste, as without tmux. The status bar shows **MOUSE OFF**; **Prefix m** switches back.

Copies made in tmux are also sent to the Windows clipboard via OSC 52 if the terminal supports it.

## Most important keys

| Key | Action |
|---|---|
| `Prefix \|` or `%` | split side by side |
| `Prefix -` or `"` | split top/bottom |
| `Alt` + arrow | switch pane (no prefix) |
| `Shift` + ←/→ | switch window (no prefix) |
| `Prefix S` | type into all panes (SYNC) on/off |
| `Prefix s` | choose session |
| `Prefix m` | mouse on/off (Windows copy/paste) |
| `Prefix [` | copy mode (vi: `v` select, `y` copy) |
| `Prefix r` | reload configuration |

`F1` shows the full overview. The help text lives in the config file itself (lines starting with `##`).

## License

[MIT](LICENSE)
