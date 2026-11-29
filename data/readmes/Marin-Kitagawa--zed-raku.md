# zed-raku

Raku support for [Zed](https://zed.dev): syntax highlighting, live linting,
formatting, hover docs, completion, an outline, and a debug session.

Everything runs through the `raku` executable already on your machine — no
native binaries are downloaded and nothing is compiled at install time beyond
the extension itself.

| Feature | Where it comes from |
| --- | --- |
| Syntax highlighting, brackets, indents, outline, text objects | tree-sitter grammar pinned in `extension.toml` |
| Diagnostics (`raku -c`) | `server/server.js` |
| Lint warnings (`raku --lint`), Raku++ only | `server/server.js` |
| Formatter (`raku --fmt`), Raku++ only | `server/server.js` |
| Hover docs (`raku doc`), completion, go-to-definition | `server/server.js` |
| Debug session, output, evaluate console | `debug/adapter.js` |

## Requirements

* Zed 1.30 or newer.
* Raku on `PATH` as `raku` (or configured, see below).
  [Raku++](https://raku.online) is recommended because it provides `--lint`,
  `--fmt`, and fast `--json` diagnostics. Rakudo works too: diagnostics fall
  back to parsing compiler output, while lint warnings and formatting are
  disabled (those are Raku++ features).
* For a **dev extension** install only: Rust with the `wasm32-wasip2` target.

## Install (dev extension)

1. Clone this repository:

   ```sh
   git clone https://github.com/Marin-Kitagawa/zed-raku
   ```

2. Install Rust if needed: <https://rustup.rs>, then

   ```sh
   rustup target add wasm32-wasip2
   ```

3. Restart Zed so it picks up the new `cargo` on `PATH`.
4. In Zed run **`zed: install dev extension`** and select the cloned directory.
5. Open a `.raku` file. Highlighting, diagnostics, and formatting should be
   active. Check **`zed: open log`** if anything is missing.

### Windows note

If `cargo build` fails with `link.exe ... extra operand`, Zed is picking up
Git's `link.exe` instead of the MSVC linker. Either install Visual Studio Build
Tools, or build with the GNU toolchain:

```powershell
rustup toolchain install stable-x86_64-pc-windows-gnu --profile minimal
rustup target add wasm32-wasip2 --toolchain stable-x86_64-pc-windows-gnu
# with mingw-w64's gcc on PATH:
cargo +stable-x86_64-pc-windows-gnu build --release --target wasm32-wasip2
```

## Configuration

```jsonc
{
  "languages": {
    "Raku": {
      // Format on save (the language server provides formatting).
      "format_on_save": "on"
    }
  },
  "lsp": {
    "raku-lsp": {
      // Optional: use a specific interpreter.
      "binary": { "path": "C:/Users/you/AppData/Local/Programs/rakupp/bin/raku.exe" },
      // Optional: turn the static linter off (Raku++ `--lint`).
      "settings": { "lint": true }
    }
  }
}
```

If you previously mapped `.raku`/`.rakumod`/etc. to Perl with `file_types`,
remove that mapping so this extension claims the files.

### Diagnostics

Diagnostics are pushed as you type (debounced, ~200 ms) from a temporary copy of
the buffer, so the project is never touched. Both the compiler check
(`raku -c`) and, with Raku++, the static linter (`raku --lint`) are used.
`-I <project>` and `-I <project>/lib` are passed so local modules resolve.

### Formatting

`raku --fmt` (Raku++) backs `textDocument/formatting`. Use **Format Document**
or `format_on_save`. With Rakudo, no formatter is available and formatting is a
no-op.

## Debugging

Run **`debugger: start`** and pick the Raku configuration, or add a
`.zed/debug.json`:

```json
[
  {
    "label": "Run current Raku file",
    "adapter": "raku-dap",
    "request": "launch",
    "program": "$ZED_FILE",
    "cwd": "$ZED_WORKTREE_ROOT",
    "args": []
  }
]
```

The adapter launches the program in a real process, streams stdout/stderr into
the debug pane, and offers an evaluate console (`raku -e ...`).

**Breakpoints and stepping are not supported.** Raku++ and Rakudo expose no
runtime breakpoint/pause API, so the adapter reports breakpoints as unverified
instead of faking them. For tracing, set `"trace": true` in the launch
configuration; `raku --trace` prints every executed statement (`file:line`) to
the debug pane.

## How it is built

```
extension.toml                 manifest: grammar, LSP, DAP
src/lib.rs                     locates raku/node, embeds and wires up both servers
languages/raku/                config.toml + tree-sitter queries
server/server.js               LSP: diagnostics, format, hover, symbols, completion
debug/adapter.js               DAP: launch, output, evaluate, terminate
debug_adapter_schemas/         debug.json schema shown in Zed
test/integration.test.js       protocol-level tests for both servers
```

The two Node scripts are compiled into the extension wasm with `include_str!`
and written to Zed's per-extension work directory (`...\Zed\extensions\work\raku\`)
on first use. That directory is the only one extension code may write to, and
it means the servers work the same for a dev extension and an installed one:
no npm install, no binary download, no absolute paths baked into the source.

Run the tests with:

```sh
node test/integration.test.js
```

Build the extension wasm with:

```sh
cargo build --release --target wasm32-wasip2
```

Zed builds the extension in debug mode on install, so the command above is
only for checking the release artifact; a dev extension can also be rebuilt
from the Extensions page.

### Grammar wasm

Zed compiles `grammars/<name>.wasm` from the pinned grammar repository during
install (it downloads wasi-sdk the first time). If you would rather not pull
Zed's ~600 MB wasi-sdk, the grammar can be built directly with Zig's
`wasm-ld` + any wasi-sysroot:

```powershell
# from the extension directory, with grammars/raku checked out at the pinned rev
zig cc -target wasm32-wasi -fPIC -Os -c -isystem <sysroot>/include/wasm32-wasip1 `
  -I grammars/raku/src -o parser.o grammars/raku/src/parser.c
zig cc -target wasm32-wasi -fPIC -Os -c -isystem <sysroot>/include/wasm32-wasip1 `
  -I grammars/raku/src -o scanner.o grammars/raku/src/scanner.c
zig wasm-ld --shared --experimental-pic --allow-undefined `
  --export=tree_sitter_raku -o grammars/raku.wasm parser.o scanner.o
```

The result must import only `env.*` (memory, table, globals, and libc
functions from tree-sitter's wasm stdlib) and export `tree_sitter_raku`,
`__wasm_apply_data_relocs`, and `__wasm_call_ctors` — otherwise tree-sitter
rejects it with "failed to parse dylink section".

The grammar itself is
[`justaperlhacker/tree-sitter-raku`](https://github.com/justaperlhacker/tree-sitter-raku),
a tested Raku fork of `tree-sitter-perl`, pinned by revision. Zed compiles the
committed `src/parser.c`; the grammar repository must keep generated files in
tree.

## Known limitations

* The grammar is Perl-derived: quote adverbs/Unicode delimiters (`q«…»`),
  `q:to/END/` heredocs, and regex bodies are only partially parsed. Syntax
  errors in those constructs can also produce false diagnostics from `raku -c`.
* Hover/completion/definition are lexical (regex over the current buffer) plus
  `raku doc` for builtins. There is no semantic symbol table.
* `-c` executes `BEGIN` blocks, as any Raku compile check does.
* Raku++'s `--lint` is opinionated (unused variables, redundant returns); set
  `"lint": false` to silence it.

## License

MIT. See `LICENSE` and `NOTICE` for the grammar/query attribution.
