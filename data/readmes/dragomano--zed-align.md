# Align

Vertically align assignments, object keys, PHP arrows, and trailing comments
in [Zed](https://zed.dev). Align works at the cursor or on a selection.

**Before**

```rust
fn main() {
    let a = 1;
    let longer = 22;
    let z = 3;

    println!("{a}, {longer}, {z}");
}
```

**After**

```rust
fn main() {
    let a      = 1;
    let longer = 22;
    let z      = 3;

    println!("{a}, {longer}, {z}");
}
```

## Install in Zed

1. Open **Extensions** in Zed with `Ctrl+Shift+X` on Windows and Linux or
   `Cmd+Shift+X` on macOS.
2. Search for **Align** by **Bugo** and select **Install**.
3. Open a file in a [supported language](extension/extension.toml). Align
   downloads its language server automatically when Zed starts it.

Automatic downloads are available for Windows x86-64, Linux x86-64 and ARM64,
and macOS on Apple silicon.

## Use Align

Place the cursor inside a block of code or select the lines to align. Run
`editor: toggle code actions` from the command palette or open the code
action menu with `Ctrl+.` on Windows and Linux or `Cmd+.` on macOS. Choose
**Align**.

At the cursor, Align looks for neighbouring lines with a shared alignment
token. For a selection, it aligns the lines the selection touches. When the
selection ends at the start of the next line, that line stays outside the
operation. Python and YAML keep their original indentation.

If you use a custom language-server list, include `align-lsp` for the relevant
language. Use `"..."` to include your other servers.

### Keep your current formatter

Use the **Align** code action for manual alignment. Set `rangeFormatting` to
`false` if you want the server to offer the code action without participating
in Zed's general formatting:

```json
{
  "lsp": {
    "align-lsp": {
      "initialization_options": {
        "rangeFormatting": false
      }
    }
  }
}
```

### Bind a key to Align

To use **Format Selections** for alignment, enable `rangeFormatting` and choose
`align-lsp` as the formatter for the language. This example sets up TypeScript
in your Zed settings:

```json
{
  "lsp": {
    "align-lsp": {
      "initialization_options": {
        "rangeFormatting": true
      }
    }
  },
  "languages": {
    "TypeScript": {
      "language_servers": ["...", "align-lsp"],
      "formatter": [{ "language_server": { "name": "align-lsp" } }]
    }
  }
}
```

Run **Format Selections** from the command palette or add a binding in your
Zed keymap:

```json
[
  {
    "context": "Editor",
    "bindings": {
      "alt-a": "editor::FormatSelections"
    }
  }
]
```

Selecting Align as the formatter replaces that language's current formatter.
Whole-buffer formatting is opt-in through `documentFormatting`. Leave it
`false` for block alignment, and use the **Align** code action if you select
the entire file. Set it to `true` to enable whole-file alignment through
Zed's **Format** command or format on save.

## Configuration

Set formatting defaults in `lsp.align-lsp.initialization_options`. Values in
`lsp.align-lsp.settings` override individual formatting options while the
server runs. The server reads `rangeFormatting`, `documentFormatting`, and
`codeActions` when it starts.

| Option | Values |
| --- | --- |
| `operatorPadding` | `left` or `right` |
| `surroundSpace` | Space counts for `colon`, `assignment`, `arrow`, `from`, and `comment` |
| `indentBase` | `firstline`, `activeline`, or `dontchange` |
| `languageConfigs` | Comment syntax overrides keyed by language name or lowercase alias |

For operators, supply spacing as `[left, right]`. Negative values keep the
operator next to its neighbour. Set the comment gap to `-1` to disable comment
alignment. A comment gap of `0` uses the default of two spaces.

See [example formatting options](examples/zed-align-options.json).

## Command-line formatter

The companion `align` command reads from standard input and writes to standard
output.

```sh
align --path src/main.rs < main.rs > aligned.rs
align --range 10:20 --language rust < main.rs
align --check --path src/main.rs < main.rs
```

## Development

The alignment engine lives in `crates/align-core` and is shared by the language
server and CLI. The Zed adapter lives in `extension/`.

```sh
cargo test --workspace --locked
cargo test --locked --manifest-path extension/Cargo.toml
cargo build --release --locked --target wasm32-wasip2 --manifest-path extension/Cargo.toml
```

The [reference harness](tools/ref-harness) compares the Rust engine with
[Better Align](https://github.com/chouzz/vscode-better-align). The
[demo files](demo/README.md) provide examples for manual testing.

## License

Align is licensed under [Apache-2.0](LICENSE). See [NOTICE](NOTICE) for
attribution to Better Align and its predecessors.
