# zed-hark

[HARK](https://github.com/hypertext-instruments/hark) for the [Zed](https://zed.dev) editor.
HARK is a rule language for matching HAR files.

For `.hark` files it adds:

- errors and warnings while you type, and formatting
- syntax highlighting, also inside regular expressions
- an outline of rules, their patterns and their sets
- indentation, bracket matching and comment toggling
- in Vim mode, `af` and `if` to select a rule

## Install

It is not in Zed's extension list yet, so install it from a clone. This needs Rust, installed with
[rustup](https://rustup.rs).

1. `git clone https://github.com/hypertext-instruments/zed-hark`
2. In Zed, run `zed: install dev extension` from the command palette.
3. Choose the `zed-hark` folder.

The first time, Zed downloads a compiler for the grammar, which can take a minute.

Errors, warnings and formatting come from the `hark` command, version 0.2.0 or newer:

```bash
cargo install --locked hark-cli
```

The rest works without it. If `hark` is not on your `PATH`, say where it is in Zed's settings:

```json
{
  "lsp": {
    "hark": {
      "binary": {
        "path": "/path/to/hark",
        "arguments": ["lsp"]
      }
    }
  }
}
```

Both lines are needed: with a `path`, Zed runs exactly what is written here.

Whether Zed formats a file when you save it is this setting, `"on"` or `"off"`:

```json
{
  "languages": {
    "HARK": { "format_on_save": "on" }
  }
}
```

## Development

The grammar is in [tree-sitter-hark](https://github.com/hypertext-instruments/tree-sitter-hark).
To move to a newer one, set `rev` in `extension.toml` to its commit and update the
highlighting from a checkout of that commit:

```bash
scripts/update-queries.sh ../tree-sitter-hark
```

This writes `highlights.scm` and `injections.scm` in `languages/hark`. Change those two in
`tree-sitter-hark`, and the other files here. CI fails if they do not match `rev`.

`src/lib.rs` only starts `hark lsp`. The language server itself is in
[hark](https://github.com/hypertext-instruments/hark/tree/main/crates/hark-lsp).

After a change, choose "Rebuild" next to the extension on Zed's extensions page.

## License

[MIT](LICENSE)
