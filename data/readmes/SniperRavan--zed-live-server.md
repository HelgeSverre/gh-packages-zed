# Live Server for Zed

A lightweight live-reload development server, built as a native Zed extension.

> **What it does:** Serves your project folder over HTTP, watches for file changes, and pushes instant reload events to the browser via SSE. CSS changes hot-swap without a full page reload.

## Architecture

```
┌──────────────┐       stdio/LSP        ┌──────────────────────┐
│  Zed Editor  │◄──────────────────────►│  live-server binary  │
│  (WASM ext)  │                        │  (native Rust)       │
└──────────────┘                        │                      │
                                        │  ┌─ HTTP server ─┐   │
     Browser ◄──── SSE ────────────────│  │  :5500         │   │
     Browser ◄──── static files ───────│  └────────────────┘   │
                                        │  ┌─ File watcher ─┐  │
                                        │  │  (notify/      │  │
                                        │  │   inotify)     │  │
                                        │  └────────────────┘  │
                                        └──────────────────────┘
```

## Installation

### 1. Install the server binary

```bash
cd server
cargo install --path .
```

This puts `live-server` in your `~/.cargo/bin/`.

### 2. Install the Zed extension

Copy or symlink the extension into Zed's extensions directory:

```bash
ln -s "$(pwd)" ~/.local/share/zed/extensions/installed/live-server
```

Or publish to the Zed extension registry (see below).

### 3. Open any HTML file in Zed

Opening an `.html` file starts the `live-server` language server without auto-starting the HTTP server. Use the bundled tasks (`Live Server: Toggle`, `Live Server: Start`, `Live Server: Start (LAN)`, `Live Server: Stop` via `Ctrl+Shift+P` → `task: spawn`) or the **`Open in Live Server`** Code Action (`Ctrl+.`) to launch the server and open your browser.

## Keybindings (`keymap.json`)

To trigger live server with keyboard shortcuts, add to your `keymap.json` (`Ctrl+K Ctrl+S` → Open Keymap):

```json
[
  {
    "context": "Editor",
    "bindings": {
      "ctrl-alt-l": ["task::Spawn", { "task_name": "Live Server: Toggle" }],
      "ctrl-alt-k": ["task::Spawn", { "task_name": "Live Server: Stop" }]
    }
  }
]
```

- **`Ctrl+Alt+L`**: Instant Toggle! Press to Start daemon; press again to Stop daemon.
- **`Ctrl+Alt+K`**: Explicit Stop.
- **Immediate Disconnect Indicator**: If the server is stopped, an overlay badge (`🔴 Live Server Stopped`) appears immediately in the bottom-right of the browser without requiring a manual refresh. Reconnecting automatically dismisses the badge.

## CLI Usage

```bash
# Toggle daemon on/off
live-server --toggle --file index.html --open

# Start daemon in background
live-server --daemon --file index.html --open

# Start daemon in background (accessible from phone/LAN via --public)
live-server --daemon --public --file index.html --open

# Stop running server
live-server --stop

# Serve directory on port 5500 with auto directory index
live-server --root . --port 5500 --open
```

## How it works

| VS Code Live Server | This (Zed) |
|---|---|
| Node.js + chokidar + WebSocket + 15 npm deps | Rust + notify + SSE, 2 crate deps |
| ~50–150ms reload latency | < 10ms reload latency |
| ~80 MB memory | < 10 MB memory |
| WebSocket handshake + injected WS client | Plain SSE (EventSource API, zero client deps) |
| Status bar widget, Live Share, Chrome debugger | Code actions, keybindings, task runner |

## Configuration

The server tracks state per workspace (`<temp_dir>/live-server-<hash>.state`) and auto-selects the first available port starting at `5500`. Override with `--port`.

## License

MIT
