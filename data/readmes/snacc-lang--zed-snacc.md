# snacc for Zed

What you need to write [snacc](https://snacc.bar), a friendly little programming language, in [Zed](https://zed.dev).

- **Mistakes show up as you type**, and most of them come with a fix.
- **Completion, hover, go to definition, rename** and the rest of what `snacc lsp` knows.
- **Colors, outline, indentation and text objects**, also while the file is half written.
- **Run `main` and single tests** with the button beside them.
- **Debug them** on Linux, with breakpoints and stepping, under Zed's own gdb.
- **Snippets** for `main` and `test`.

## Getting started

You need snacc itself, [here is how to get it](https://snacc.bar/manual/docs/start). The extension looks for it in your `PATH` and downloads nothing.

The extension isn't in Zed's list yet. Clone this repository, run `zed: install dev extension` in Zed and pick the folder. Zed builds it, for which Rust has to come from [rustup](https://rustup.rs).

## Settings

These are worth having in your `settings.json`:

```json
{
  "code_lens": "on",
  "languages": {
    "snacc": {
      "format_on_save": "on",
      "code_actions_on_format": { "source.organizeImports": true },
      "semantic_tokens": "combined",
      "inlay_hints": { "enabled": true }
    }
  }
}
```

`code_lens` puts `run test` above each test, run by the language server, which finds the program of the file by itself. `semantic_tokens` colors names by what they are.

If snacc is not in your `PATH`:

```json
{ "lsp": { "snacc": { "binary": { "path": "~/somewhere/snacc" } } } }
```

Tasks and the debugger still need `snacc` in the `PATH`.

## Running and tests

The button beside `main` runs the file, the one beside a test runs that test. A test in a folder below the program, say `screen/view.sn`, cannot be run from its file alone. Open the program as the project and pick *from the project* in the menu of the button, or use the `run test` lens.

A test whose name has a `\` or a `{` in it gets no button.

## Debugging

Pick the debug entry of `main` or of a test. Zed builds the program and starts it under [gdb](https://sourceware.org/gdb/), so you need gdb 14 or newer and Linux.

- Values look the way gdb shows them, like `{tag = Circle, Circle = {radius = 1}}`.
- Debugging a test picks every test whose name holds its name.
- To stop at a panic, set a breakpoint on `die`.

## Something is off?

Tell us in the [issues](https://github.com/snacc-lang/zed-snacc/issues), we'd love to hear it. `zed: open log` shows why a server did not start. How to change something is in [CONTRIBUTING](CONTRIBUTING.md).

## License

[The Unlicense](LICENSE).
