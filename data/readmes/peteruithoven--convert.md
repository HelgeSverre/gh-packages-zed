# Inline Convert for Zed

Inline Convert is a Zed extension that adds code actions for converting units in Markdown and Plain Text buffers.

## Current scope

- Markdown and Plain Text only
- Code actions for the current line or current selection
- Conversion syntax using `to`, `in`, `as`, `->`, or `=>`
- Quantity and unit parsing powered by `iridium-units`

## How it works

Place the cursor on a line such as `10 cm to m`, `10cm->m`, or `2.5e3 g as kg`, then open code actions in Zed and choose one of these actions:

- `Convert selection`
- `Convert expression on line`

The extension rewrites the text to include the result, for example `10 cm to m = 0.1 m`.

## Local development

This repository pins Rust `1.94.0` via `rust-toolchain.toml` because `iridium-units` currently requires it.
The Zed extension itself is compiled for `wasm32-wasip2`, so make sure that target is installed too.

1. Install the language server binary on your `PATH`:

   ```sh
   cargo install --path language-server
   ```

2. Install the Rust target Zed needs for compiling the extension:

   ```sh
   rustup target add wasm32-wasip2 --toolchain 1.94.0
   ```

3. Install this repository as a dev extension in Zed with `zed: install dev extension`.

4. Test from a saved Markdown or Plain Text file.

## Build checks

```sh
cargo check -p inline-convert
cargo test -p convert-language-server
```

## Notes

- The outer parser is intentionally small and only owns the conversion syntax on each line.
- `iridium-units` handles the actual quantity parsing, target-unit parsing, and dimensional compatibility.
- v1 should be tested against these abbreviated units: `mm`, `cm`, `m`, `km`, `in`, `ft`, `mi`, `mg`, `g`, `kg`, `oz`, `lb`.
