<p align="center">
  <img src="https://raw.githubusercontent.com/kay-ki/atthis/main/icon.png" width="96" alt="Atthis">
</p>

<h1 align="center">Atthis</h1>

<p align="center">Neutral grey interface, petrol accent, Snazzy-inspired syntax colors. Light and dark.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=kayki.atthis"><img src="https://vsmarketplacebadges.dev/version-short/kayki.atthis.svg?label=VS%20Marketplace&labelColor=1f1f23&color=0e7a80" alt="VS Marketplace"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0e7a80?labelColor=1f1f23" alt="MIT"></a>
</p>

<p align="center">
  <a href="#vs-code">VS Code</a> ·
  <a href="#neovim">Neovim</a> ·
  <a href="#zed">Zed</a> ·
  <a href="#ghostty">Ghostty</a> ·
  <a href="#tmux">tmux</a> ·
  <a href="#other-terminals">Other terminals</a>
</p>

| Atthis Light | Atthis Dark |
|---|---|
| ![Atthis Light](https://raw.githubusercontent.com/kay-ki/atthis/main/images/light.png) | ![Atthis Dark](https://raw.githubusercontent.com/kay-ki/atthis/main/images/dark.png) |

![Palette](https://raw.githubusercontent.com/kay-ki/atthis/main/images/palette.png)

## Install

### VS Code

Search for *Atthis* in the Extensions view, or run:

```
code --install-extension kayki.atthis
```

Then pick *Atthis Light* or *Atthis Dark* via *Preferences: Color Theme*. Works with the classic layout and with VS Code's modern UI.

### Neovim

With [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{ "kay-ki/atthis", lazy = false, priority = 1000 }
```

Then `:colorscheme atthis` follows `background`. `atthis-light` and `atthis-dark` pick one.

### Zed

Copy [`zed/themes/atthis.json`](zed/themes/atthis.json) to `~/.config/zed/themes/`, then pick *Atthis Light* or *Atthis Dark* in the theme selector.

### Ghostty

Copy [`ghostty/Atthis Light`](ghostty/) and [`ghostty/Atthis Dark`](ghostty/) to `~/.config/ghostty/themes/`, then add to your config:

```
theme = light:Atthis Light,dark:Atthis Dark
```

### tmux

With [TPM](https://github.com/tmux-plugins/tpm), in `~/.tmux.conf`:

```
set -g @atthis_variant 'dark'
set -g @plugin 'kay-ki/atthis'
```

Use `'light'` for the light variant. Without TPM, source [`tmux/atthis-dark.conf`](tmux/) or [`tmux/atthis-light.conf`](tmux/) from your config.

### Other terminals

[`terminal/`](terminal/) has both variants in the [Gogh](https://github.com/Gogh-Co/Gogh) YAML format: 16 ANSI colors, background, foreground, cursor and selection.

## Credits

The syntax colors and the structure of the theme follow [Snazzy Light](https://github.com/loilo/vscode-snazzy-light) by Florian Reuschel, which is based on Sindre Sorhus' [hyper-snazzy](https://github.com/sindresorhus/hyper-snazzy).

## License

MIT
