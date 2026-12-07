# Total for Zed

Total is a Zed extension that adds up a list of numbers or prices in Markdown and Plain Text buffers, via an **Add total** code action.

## How it works

Place the cursor in a list, or select some of its lines, then open code actions in Zed and choose `Add total`.

```text
€ 41,50 Timetimer
€ 17,99 Megafoon
€ 12,99 SmartGames IQ Puzzler Pro
```

becomes

```text
€ 41,50 Timetimer
€ 17,99 Megafoon
€ 12,99 SmartGames IQ Puzzler Pro
€ 72.48 total
```

- With a **selection**, only the selected lines are added up.
- Without a selection, the block of consecutive non-blank lines around the cursor is used.
- The total is added below the last line, with the same indentation.
- Running it again replaces an existing `… total` line instead of counting it twice.

## Line format

`[- ][€|$|£|¥] number [label]`

- Works with `,` and `.` as decimal separator: `41,50`, `41.50`.
- Thousands separators are understood: `1.234,56`, `1,234.56`. A single separator followed by exactly three digits (`1.234`) counts as thousands, except after a leading `0` (`0.125`).
- The currency symbol is optional. The total uses the first one found.
- Negative amounts (`-5,00`) are subtracted.
- Lines that don't start with a number (headings, text) are ignored, as are times (`10:00`), dates (`2026-12-06`) and numbered list items (`1. apples`).
- The total is always written with a `.` decimal separator and at least two decimals when prices are involved. Sums use exact decimal arithmetic.

## Local development

This repository pins Rust `1.94.0` via `rust-toolchain.toml`. The extension is compiled for `wasm32-wasip2`.

1. Install the language server binary on your `PATH`:

   ```sh
   cargo install --path language-server
   ```

2. Install the Rust target Zed needs:

   ```sh
   rustup target add wasm32-wasip2 --toolchain 1.94.0
   ```

3. Install this repository as a dev extension in Zed with `zed: install dev extension`.

## Build checks

```sh
cargo check -p total
cargo test -p total-language-server
```
