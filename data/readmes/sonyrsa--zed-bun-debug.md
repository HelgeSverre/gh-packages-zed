# zed-bun-debug

Debug **Bun** JavaScript/TypeScript applications directly inside **Zed** with breakpoints, stepping, and variable inspection.

## Why?

Zed's built-in `JavaScript` debug adapter uses `vscode-js-debug`, which speaks the Node/Chrome DevTools Protocol. Bun runs on JavaScriptCore and speaks the **WebKit Inspector Protocol**, so breakpoints set with Zed's default adapter never hit.

This extension registers a dedicated `Bun` stdio Debug Adapter Protocol (DAP) adapter backed by [`bun-dap-shim`](https://github.com/jakcharvat/bun-dap-shim). On first debug run, it automatically downloads `bun-dap-shim.js` from this repo's GitHub Releases and runs it using Zed's managed Node binary (`zed::node_binary_path()`).

- Works on **macOS**, **Linux**, and **Windows**.
- No manual Node.js or `bun-dap-shim` setup required.
- Leaves Zed's built-in `JavaScript` adapter untouched for Node.js/browser projects.

## Prerequisites

- [Zed](https://zed.dev/)
- [Bun](https://bun.sh/) installed and available on your `PATH`

## Installation

### Option A: Zed Extension Registry (once published)
1. Open Extensions in Zed (`Cmd+Shift+X` / `Ctrl+Shift+X`).
2. Search for **Bun Debug** and click **Install**.

### Option B: Install as Dev Extension (local)
1. Install Rust and the WASI target:
   ```bash
   rustup target add wasm32-wasip2
   ```
2. Clone this repo:
   ```bash
   git clone https://github.com/sonyrsa/zed-bun-debug.git
   ```
3. In Zed, open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) → run **`zed: install dev extension`** → select the cloned `zed-bun-debug` folder.

## Setup (`.zed/debug.json`)

Create `.zed/debug.json` in your project root:

```json
[
  {
    "label": "Debug Bun API",
    "adapter": "Bun",
    "request": "launch",
    "program": "$ZED_WORKTREE_ROOT/src/index.ts",
    "cwd": "$ZED_WORKTREE_ROOT",
    "runtime": "bun",
    "watchMode": false,
    "stopOnEntry": false
  },
  {
    "label": "Debug Current File (Bun)",
    "adapter": "Bun",
    "request": "launch",
    "program": "$ZED_FILE",
    "cwd": "$ZED_WORKTREE_ROOT",
    "runtime": "bun",
    "stopOnEntry": false
  },
  {
    "label": "Attach Bun Inspector (localhost:6499)",
    "adapter": "Bun",
    "request": "attach",
    "url": "ws://localhost:6499/"
  }
]
```

> **Tip:** `*.test.ts` files run via `bun test` automatically when launched with `Debug Current File (Bun)`.

### Start Debugging
1. Set a breakpoint in your code.
2. Press `F4` (or run `debugger: start`).
3. Choose one of the `Bun` configurations above.

## Using a Local `bun-dap-shim` Build (Optional)

To bypass the GitHub Release download and use your own build of `bun-dap-shim`, set `dap.Bun.binary` in `~/.config/zed/settings.json`:

```json
{
  "dap": {
    "Bun": {
      "binary": "/absolute/path/to/bun-dap-shim/dist/bun-dap-shim.js"
    }
  }
}
```

## Configuration Reference

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `"launch" \| "attach"` | required | Launch a new Bun process or attach to a running inspector |
| `program` | `string` | — | Entry file path (for `launch`) |
| `cwd` | `string` | — | Working directory for the Bun process |
| `runtime` | `string` | `"bun"` | Bun executable name or path |
| `runtimeArgs` | `string[]` | `[]` | Extra arguments passed to `bun` |
| `args` | `string[]` | `[]` | Arguments passed to your program |
| `env` | `Record<string, string>` | `{}` | Environment variables for the debuggee |
| `watchMode` | `boolean \| "hot" \| "watch"` | `false` | Enable Bun watch/hot reload mode |
| `stopOnEntry` | `boolean` | `false` | Pause on the first line on launch |
| `url` | `string` | — | WebSocket inspector URL (for `attach`, e.g. `ws://localhost:6499/`) |

## Troubleshooting

- **Port already in use:** stop any existing dev server on your app port before using `launch`, or start it with `bun --inspect=localhost:6499 src/index.ts` and use `Attach Bun Inspector`.
- **Breakpoints not hit:** make sure `.zed/debug.json` uses `"adapter": "Bun"` (not `"adapter": "JavaScript"`).
- **Check Zed logs:** open `~/Library/Logs/Zed/Zed.log` (macOS) or `~/.local/share/zed/logs/Zed.log` (Linux) and look for `bun-debug` / `dap` entries.
- **Release asset missing error:** ensure at least one `v*` GitHub Release exists with `bun-dap-shim.js` attached.

## Credits

- [`jakcharvat/bun-dap-shim`](https://github.com/jakcharvat/bun-dap-shim) — stdio DAP shim wrapping Bun's `bun-debug-adapter-protocol`.
- [Bun](https://bun.sh/) — `bun-debug-adapter-protocol`.

## License

MIT — see [LICENSE](LICENSE).
