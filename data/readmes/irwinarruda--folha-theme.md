<p align="center">
  <img src="assets/logo-dark.svg#gh-dark-mode-only" alt="folha" width="300">
  <img src="assets/logo-light.svg#gh-light-mode-only" alt="folha" width="300">
</p>

<h3 align="center">Leaf green on stone, with the contrast to read code all day.<br>Shade for the dark, Dew for the light.</h3>

<p align="center">
  <a href="https://github.com/irwinarruda/folha-theme/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/irwinarruda/folha-theme/check.yml?branch=main&label=contrast%20check&labelColor=0D0E0B" alt="Contrast check status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-018118?labelColor=0D0E0B" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Neovim%20%C2%B7%20Vim%20%C2%B7%20VS%20Code%20%C2%B7%20Cursor%20%C2%B7%20Zed%20%C2%B7%20Ghostty%20%C2%B7%20OpenCode%20%C2%B7%20T3%20Code%20%C2%B7%20Herdr%20%C2%B7%20favo-E8EAE4?labelColor=0D0E0B" alt="Neovim, Vim, VS Code, Cursor, Zed, Ghostty, OpenCode, T3 Code, Herdr and favo">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#why-folha">Why Folha</a> ·
  <a href="SPEC.md">The spec</a> ·
  <a href="https://github.com/irwinarruda/irwin-ui">Design system</a> ·
  <a href="APPS.md">For apps</a> ·
  <a href="CREDITS.md">Credits</a>
</p>

<p align="center">
  <img src="assets/preview-shade.png#gh-dark-mode-only" alt="TypeScript code in Folha Shade, with leaf green keywords, sky functions, aqua types and jade strings on a near-black background" width="820">
  <img src="assets/preview-dew.png#gh-light-mode-only" alt="TypeScript code in Folha Dew, with the same color roles on an off-white background" width="820">
</p>

<p align="center">
  <img src="assets/palette-shade.svg#gh-dark-mode-only" alt="Folha Shade code colors" width="820">
  <img src="assets/palette-dew.svg#gh-light-mode-only" alt="Folha Dew code colors" width="820">
</p>

Folha is a leaf, in Portuguese. It is a green theme for everything around your code: your editor, your terminal and your coding agents. It is also one of the themes of [irwin-ui](https://github.com/irwinarruda/irwin-ui), [Irwin Arruda](https://www.irwinarruda.com)'s design system, with a palette for apps and websites. Its siblings are [Favo](https://github.com/irwinarruda/favo-theme), [Barro](https://github.com/irwinarruda/barro-theme) and [Lila](https://github.com/irwinarruda/lila-theme), built the same way. Switch GitHub between dark and light to see both variants.

## Why Folha

**Leaf green on stone.** A vivid green on grays that keep only a trace of it, no stronger than the blue in Barro's slate. The surfaces stay out of the way, and green is rare enough to mean something. Shade is the dark under the leaves, and dew is the pale water on them in the morning, so each variant is named after its own surfaces.

| Variant         | Mode  | Surfaces                     |
| --------------- | ----- | ---------------------------- |
| **Folha Shade** | dark  | Near-black, a trace of green |
| **Folha Dew**   | light | Off-white, a trace of green  |

**Leaf green leads.** Keywords carry the green, so a file has a shape before you read a word of it.

**Each color has one job.** Sky is what runs, aqua is the shape of data, jade is text, lavender is a fixed value, amber is what was passed in, and rose is a pattern. Errors get a red of their own, so a problem never looks like a pattern. Variables and properties stay in the plain text color, so color marks structure rather than everything.

**Two greens that never blur.** The brand is a warm leaf green, and strings and success are jade, a cool one. The check keeps them apart in both variants, in code and in apps.

**Tags and components never blur.** In JSX, `<section>` is leaf green and `<LeafList>` is aqua italic, so you can see what is markup and what is yours.

**Italic means "from somewhere else".** Parameters, type parameters, attributes and components are italic, because they arrive from outside the line you are reading.

**One green, white text.** Buttons are leaf green, `#018118`, with white text, the same in both variants.

**Contrast is a contract, not a feeling.** These numbers are checked on every commit:

|                                      | Shade  | Dew    |
| ------------------------------------ | ------ | ------ |
| Weakest code color on the background | 8.29:1 | 4.62:1 |
| Comments on the background           | 7.29:1 | 5.27:1 |
| Weakest code color on a selection    | 5.51:1 | 3.65:1 |
| Closest two code colors (OKLab)      | 0.11   | 0.13   |
| Errors on the background             | 5.86:1 | 5.17:1 |
| White on the leaf green              | 5.05:1 | 5.05:1 |

Shade clears WCAG AAA, and Dew clears AA, for all code. Everything else is in [SPEC.md](SPEC.md): every color, every token rule and every interface rule, written so you can port Folha to anything.

## Install

Clone this repository for any app below that copies files, or run `bun run install-themes` from a clone to copy the Ghostty, Zed, OpenCode, T3 Code, Herdr and favo files and install the VS Code and Cursor extension at once.

### Neovim

Written in Lua, and tested on Neovim 0.13. With [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "irwinarruda/folha-theme",
  name = "folha",
  lazy = false,
  priority = 1000,
  config = function()
    require("folha").setup({ transparent = false, italics = true })
    vim.cmd.colorscheme("folha-shade")
  end,
}
```

Use `folha-dew` for the light variant. It covers tree-sitter, LSP semantic tokens, diagnostics and popular plugins: gitsigns, Telescope, nvim-cmp, blink.cmp, which-key, noice, nvim-notify, indent-blankline, rainbow-delimiters, neo-tree, nvim-tree, Trouble, nvim-dap, lazy.nvim, mason, alpha-nvim and fzf-lua.

For lualine, set `theme = "folha"`.

### Vim

With [vim-plug](https://github.com/junegunn/vim-plug):

```vim
Plug 'irwinarruda/folha-theme', { 'rtp': 'vim' }

set termguicolors
colorscheme folha-shade
```

The light variant is `folha-dew`.

Without a plugin manager, copy `vim/colors/*.vim` to `~/.vim/colors/`. Colors are approximated in 256-color terminals, so use `termguicolors` when you can.

### VS Code and Cursor

Folha is not in the VS Code Marketplace or on Open VSX yet. Until it is, build the extension from a clone, which needs [Bun](https://bun.sh):

```sh
cd vscode
bunx @vscode/vsce package --no-dependencies
code --install-extension folha-theme-*.vsix
```

For Cursor, use `cursor --install-extension` in the last line.

Then pick a Folha variant with `Preferences: Color Theme`.

It covers language server highlighting, rainbow brackets, diffs, the terminal and the whole interface. In `settings.json`, the theme ids are `folha-shade` and `folha-dew`.

### Zed

Copy [`zed/themes/folha.json`](zed/themes/folha.json) to `~/.config/zed/themes/`, then pick a Folha variant from the theme selector.

For the full effect, add [`zed/semantic-tokens.jsonc`](zed/semantic-tokens.jsonc) to your Zed settings. It turns on language server highlighting and maps it to Folha, including read-only variables, which a Zed theme can't do alone.

### Ghostty

Copy the files in `ghostty/` to `~/.config/ghostty/themes/`, then set one in your config, or a pair that follows your system:

```
theme = light:folha-dew,dark:folha-shade
```

### OpenCode

Copy `opencode/*.json` to `~/.config/opencode/themes/`, then run `/theme` to pick one.

### T3 Code

Copy `t3code/*.json` to `~/.t3/userdata/themes/`, then run `t3 theme set folha-shade`. These have to be real files, because T3 Code ignores symlinks there.

### Herdr

Paste the contents of `herdr/folha-shade.toml`, or `herdr/folha-dew.toml`, into `~/.config/herdr/config.toml`, replacing any `[theme]` section, then run `herdr server reload-config`.

### favo

Copy `favo/*.json` to `~/.favo/themes/`, then run `favo theme folha-shade`, or press `t` in [favo](https://github.com/irwinarruda/favo-cli) to pick one.

## Apps and websites

Folha has a palette for websites and apps too: stone, twelve steps for every Folha color, and tokens with one job each, ready as CSS, Tailwind and JSON, with [shadcn/ui](APPS.md#shadcnui) wired up. [APPS.md](APPS.md) has it all.

Folha is one of the themes of [irwin-ui](https://github.com/irwinarruda/irwin-ui), the design system behind [irwinarruda.com](https://www.irwinarruda.com) and The Chatbot. Type, brand marks and patterns live there. Folha stays complete by itself: [SPEC.md](SPEC.md) and [APPS.md](APPS.md) are all you need to use it.

## Port it

Folha is one [`palette.json`](palette.json) and one [spec](SPEC.md). If your favorite app is missing, the spec has everything you need, and [CONTRIBUTING.md](CONTRIBUTING.md) explains how to add it here.

## Credits

Folha is the youngest sibling of Favo, Barro and Lila, and like them it is inspired by how [Dracula](https://draculatheme.com) handles contrast and syntax highlighting, especially in TypeScript projects. The full story, including Folha's closest relatives, is in [CREDITS.md](CREDITS.md).

## License

[MIT](LICENSE) for the code, the palette and the documents. The marks in `assets/` are irwin-ui's, and are not covered by it.
