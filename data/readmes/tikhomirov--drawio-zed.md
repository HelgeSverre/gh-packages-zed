<div align="center">

# drawio-zed

![Release](https://img.shields.io/github/v/release/tikhomirov/drawio-zed?color=2ea043)
![License](https://img.shields.io/github/license/tikhomirov/drawio-zed?color=blue)
![Zed](https://img.shields.io/badge/Zed-1.33%2B-0084ff)
![Rust](https://img.shields.io/badge/Rust-wasm32--wasip2%20%2B%20native-orange)

**English** | [Русская версия](README.ru.md)

**Preview `.drawio` (diagrams.net) files directly from Zed — in a separate native window, rendered by the official draw.io viewer, with live reload on every save.**

<img src="docs/preview.png" width="92%" style="border-radius:12px; border:1px solid #d0d7de;" alt="drawio-zed preview window: diagram Zed → drawio-preview → WebView + viewer.js">

</div>

## Features

- **Auto-preview**: open a `.drawio` file in Zed — a native window with the diagram appears by itself.
- **Live reload**: edit and save the file (in Zed, draw.io desktop, or any editor) — the preview updates without restarting.
- **Native rendering**: the diagram is drawn by the official `viewer-static.min.js` (jgraph/drawio) inside a WebView — with all pages, compressed pages, and built-in navigation.
- **Dark mode**: follows the system theme (`prefers-color-scheme`), just like Zed.
- **No duplicates**: opening the same file again focuses the existing window instead of creating a second one.
- **Slash command** `:preview-drawio` — open the preview manually, with an optional file argument.
- **Standalone CLI**: `drawio-preview file.drawio` works without Zed too.

> The preview is view-only: editing happens in draw.io itself; the window only shows the current version of the file.

## Quick start

Requirements: **Zed 1.33+**, Linux x86_64 (glibc ≥ 2.39, e.g. Ubuntu 24.04+).

### Option 1 — from a release (recommended)

Install the extension archive from the release — the preview binary downloads automatically on the first `.drawio` open:

```sh
mkdir -p ~/.local/share/zed/extensions/installed/drawio-preview
curl -fL -o /tmp/drawio-zed-extension.zip \
  https://github.com/tikhomirov/drawio-zed/releases/download/v0.1.0/drawio-zed-extension-v0.1.0.zip
unzip -o /tmp/drawio-zed-extension.zip \
  -d ~/.local/share/zed/extensions/installed/drawio-preview
```

Restart Zed and open any `.drawio` file — the preview window will appear.

If you also want the binary standalone (or prefer it on `PATH` so the extension downloads nothing):

```sh
curl -fL -o ~/.local/bin/drawio-preview \
  https://github.com/tikhomirov/drawio-zed/releases/download/v0.1.0/drawio-preview-x86_64-unknown-linux-gnu
chmod +x ~/.local/bin/drawio-preview
drawio-preview ~/path/to/diagram.drawio
```

### Option 2 — build from source

Requires Rust (the `wasm32-wasip2` target) and Docker (to build the native binary; no GTK/WebKit headers needed on the host):

```sh
git clone https://github.com/tikhomirov/drawio-zed.git
cd drawio-zed
make install   # binary (Docker) + wasm extension + grammar → Zed
```

Then restart Zed.

## Usage

| Scenario | What happens |
|---|---|
| Open a `.drawio` file in Zed | Zed starts `drawio-preview --lsp`; on `didOpen` the preview window appears |
| `:preview-drawio` in Zed | opens the preview for the file from the argument, or the first `.drawio` in the project root |
| Close the `.drawio` file in Zed | the preview window shuts down |
| Change the file on disk | watcher → SSE → the window redraws (~80 ms debounce) |
| Open the same file again | the existing window gets focus (`/focus`); no second window is created |
| `drawio-preview <file> [--port N]` | standalone mode without Zed |

## How it works

```mermaid
flowchart LR
    subgraph Zed
        LSP["drawio-preview --lsp<br/>(language server)"]
    end
    FS[(".drawio file<br/>on disk")] --> BIN
    LSP -->|"didOpen: spawn detached"| BIN["drawio-preview &lt;file&gt;<br/>HTTP server + watcher"]
    BIN -->|"SSE: reload"| WV["WebView<br/>viewer.js"]
    BIN -->|"/diagram"| WV
```

Two triggers, one native binary:

1. **LSP mode.** The extension declares `drawio-preview` as the language server for the `Drawio` language. On `textDocument/didOpen` the server spawns a detached preview process (`process_group(0)`); on `didClose` it asks it to shut down (`GET /shutdown`).
2. **Slash command.** Launches the binary with the file path via `sh -c 'nohup … &'` (a synchronous `ProcessCommand::output()` would block).

Deduplication and focus live entirely on the binary side: a lock file `$TMPDIR/drawio-<hash16>.lock` holding the port; a live instance (`/ping`) receives `/focus` and raises its window, and the new process exits.

The preview page uses the official viewer: it unpacks `<mxfile>`/`<diagram>` itself (including compressed pages), and live reload is implemented with the idempotent `GraphViewer.processElements()`. The watcher observes the file's parent directory, so it survives atomic saves ("write temp file + rename") typical of editors.

## Project structure

```text
extension/                  Zed extension (wasm, zed_extension_api 0.7)
  extension.toml            manifest: Drawio language, xml grammar, slash command
  languages/drawio/         language configuration (path_suffixes = drawio)
  src/lib.rs                binary lookup: PATH → cache → GitHub Releases
preview/                    native drawio-preview binary
  src/main.rs               HTTP server, LSP loop, watcher, WebView window
  assets/                   index.html + viewer-static.min.js (rust-embed)
scripts/build-grammar.sh    tree-sitter-xml → WASM (same flags Zed uses)
examples/example.drawio     sample diagram
docs/preview.png            README screenshot
Dockerfile.builder          builder image (rust:1 + GTK/WebKit headers)
```

## Development

```sh
make build       # native binary in Docker → target/release/drawio-preview
make build-ext   # wasm extension → extension/extension.wasm
make grammar     # tree-sitter-xml → extension/grammars/xml.wasm
make test        # cargo test (in Docker)
make symlink     # ~/.local/bin/drawio-preview → target/release
make install     # everything at once: build + install into Zed
make preview DEV_FILE=/path/to/file.drawio
make clean
```

## Known limitations

- The preview opens in a **separate native window**: an embedded pane inside the editor (like Markdown Preview) is not available to extensions — the Zed Extension API currently has neither views nor webviews ([zed-industries/zed#21208](https://github.com/zed-industries/zed/issues/21208)). Once Zed ships a visual API, the preview will move into a pane.
- A binary is published for **Linux x86_64**; for macOS/Windows build from source (`make build` — the tao branch exists in the code but is untested on those platforms).
- The preview is view-only: page navigation and zoom are available; editing happens in draw.io.

## License and acknowledgments

MIT — see [LICENSE](LICENSE).

Rendering is provided by the official viewer from [jgraph/drawio](https://github.com/jgraph/drawio); syntax highlighting by [tree-sitter-xml](https://github.com/tree-sitter-grammars/tree-sitter-xml). The extension is built on [zed_extension_api](https://docs.rs/zed_extension_api).
