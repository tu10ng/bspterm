# Bspterm

![screenshot](example/example1.png)

GPU-accelerated terminal manager for SSH/Telnet sessions — fork of [Zed](https://github.com/zed-industries/zed).

## Core Features

### Session Management

| Feature | Description |
|---------|-------------|
| SSH / Telnet | Connect to remote hosts over SSH or raw Telnet |
| Remote Explorer | Tree-based session browser with quick-add, group folders, and filter by name/tags/host/username |
| Multi-connection | Send commands to multiple sessions simultaneously with per-terminal interval control |
| Auto-reconnection | Preserves full scrollback on reconnect — no history lost |
| Agent fallback | Auto-detect connection mode (ACP → Terminal fallback) for mixed environments |

### Terminal Experience

| Feature | Description |
|---------|-------------|
| GPU rendering | Hardware-accelerated terminal via GPUI framework |
| Gutter | Line numbers, timestamps, relative line numbers, logic line wrapping |
| Fish-style autosuggestion | Ghost text completion from command history, accepts by word or full line |
| Word highlight | VSCode-style: click/highlight a word to see all occurrences, persistent highlight with 8-color rotation |
| Number/IPv4 hover | Hover numbers or IPs to see decimal/hex/binary/octal/IPv4 formats |
| Bracketed paste | Auto-detects bracketed paste mode; falls back to line-by-line send for GDB/network CLI |
| Vi mode | Full vim keybindings for terminal navigation and editing |
| Multi-cursor | Multiple cursors in terminal output |
| Scrollback | Unlimited scrollback with absolute line tracking |
| Export | Export terminal content with optional timestamps |

### Automation

| Feature | Description |
|---------|-------------|
| Python scripting | JSON-RPC API over Unix socket — `terminal.send`, `terminal.read`, `terminal.wait_for`, `terminal.run` |
| Automation rules | Trigger-based engine: send text/credentials/scripts on wakeup, connect, or pattern match |
| Command panel | Per-terminal command persistence, cycle send, broadcast, Ctrl+F search, export to Python script |
| Function bar | Custom buttons with parameter UI — string, number, boolean, choice, password types |
| Abbreviations | Trigger word → expansion text (e.g. `g` → `git`), triggered by Space or Enter |
| Button bar | Quick-access buttons with `@params` support |
| Shortcut bar | Configurable shortcut buttons docked at bottom |

### File & Log Tools

| Feature | Description |
|---------|-------------|
| SFTP panel | Remote file browser and transfer over SSH |
| Log tracer | Terminal log analysis, Docker code search, call graph visualization |
| Session logging | Automatic logging with group-based folder organization |
| Editor panel | Built-in text editor pane for viewing and editing files |

### Theming & UI

| Feature | Description |
|---------|-------------|
| 5 custom themes | Bspterm Light, Bspterm Dark, Green on Black, Yellow on Black, Green on Gray |
| Dockable panels | Flexible panel layout — drag, resize, split |
| Cross-platform | Linux, Windows, macOS |
| Multi-tab | Grouped terminal tabs with drag-to-reassign |

## Installation

Download from [Releases](https://github.com/tu10ng/wirsterm/releases):

| File | Description |
|------|-------------|
| `bspterm-linux-x86_64.tar.gz` | Linux binary |
| `bspterm-windows-x86_64.zip` | Windows binary |
| `bspterm-config.zip` | Default config files and example scripts |

Config directory: `~/.config/bspterm/` (respects `$HOME` on Windows).

**Install from source** (requires Rust):

```sh
./script/install-linux
```

## Development

See [CLAUDE.md](./CLAUDE.md) for architecture overview, build commands, and coding guidelines.

## License & Acknowledgments

Bspterm is a fork of [Zed](https://github.com/zed-industries/zed), a high-performance code editor. Zed's editor features are retained as auxiliary tools.

Licensed under GPL-3.0-or-later.
