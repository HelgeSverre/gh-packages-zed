<p align="center"><img src="media/icon.png" width="112" alt=""></p>

<h1 align="center">PR Walkthrough for Zed</h1>

<p align="center">Understand a pull request one piece at a time: plain pseudo-code, linked line by line to the real code.</p>

<p align="center"><a href="https://pedrossdemelo.github.io/pr-walkthrough-vscode/"><b>What a walkthrough is</b></a> · <a href="https://github.com/pedrossdemelo/pr-walkthrough-vscode">VS Code version</a></p>

![The real code on the left, its explanation on the right. The explanation under the cursor underlines the real lines it stands for](media/zed.png)

## What you can do

In a piece (a `.pwpy` file):

| Do this | Vim mode | What happens |
|---|---|---|
| Hover a line | `g h` | Shows the real lines, as a diff |
| Go to definition | `g d` | Jumps to the real code. `ctrl-o` comes back |
| Go to definition in a split | `ctrl-w g d` | Opens the real code beside |
| Move the cursor | | Underlines the real lines in the other pane |
| Code actions, `cmd-.` | | Next piece, previous piece, any piece |
| Outline, project symbols | `g s` | Blocks of this piece, all the pieces |

## Install

It isn't in Zed's extension list yet. This copies the built extension into Zed's extensions folder:

```bash
curl -fsSL https://raw.githubusercontent.com/pedrossdemelo/pr-walkthrough-vscode/main/plugin/skills/pr-walkthrough/scripts/install_zed_extension.sh | bash
```

Or clone this repo and run `zed: install dev extension`. That needs Rust.

To try it, open `example/pr-walkthrough-example` in Zed, then `00-start-here.pwpy`.

## Make a walkthrough

A [Claude Code skill](https://github.com/pedrossdemelo/pr-walkthrough-vscode#getting-started) writes them. Open a repo on a PR branch and ask: *walk me through this PR*.

## Settings

All optional, in Zed's `settings.json`:

```jsonc
{
  // "Next" and "Previous" links at the top of each piece
  "code_lens": "on",
  "languages": {
    // Real line numbers in front of each line. Zed hides them in git-ignored folders.
    "PR Walkthrough": { "inlay_hints": { "enabled": true } },
    // The other way round: hover real code to see its explanation, once a piece is open.
    // Also for Rust, TypeScript, TSX, JavaScript and Go.
    "Python": { "language_servers": ["pr-walkthrough-lsp", "..."] }
  },
  // Turn off what you don't want: the light on the real lines, the links above a piece, the line numbers
  "lsp": {
    "pr-walkthrough-lsp": { "initialization_options": { "highlight": false, "lenses": false, "line_numbers": false } }
  }
}
```

## How it differs from VS Code

Zed doesn't let extensions add panels or draw in other files. So there is no list of pieces in the
sidebar, and the underline is an information message on the real lines: it counts in Zed's
problems while the cursor is on a linked line.

## Privacy

The extension downloads its language server from this repo's releases. The server makes no network
requests: it reads the walkthrough folder and the files it links to.

## Development

```bash
cargo test -p pr-walkthrough-lsp                     # unit tests, and the real binary over the protocol
cargo build --release --target wasm32-wasip2         # the extension itself
```

[MIT license](LICENSE)
