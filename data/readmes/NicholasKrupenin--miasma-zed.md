# Miasma for Zed

A port of [miasma.nvim](https://github.com/xero/miasma.nvim) by [xero](https://github.com/xero) to the
[Zed](https://zed.dev) editor: a dark theme in muted greens, browns and sand, inspired by the woods.

The syntax colors follow the original Vim colorscheme group by group (keywords, strings, functions, types,
constants…), so code looks the same as in Neovim. The editor UI (panels, tabs, status bar) is built from the
same palette.

The theme family contains:

- **Miasma**: dark, the port itself.
- **Miasma Light**: an extra light variant made from the same palette. Miasma has no light theme upstream.

## Palette

| Role | Color |
|---|---|
| Background | `#222222` |
| Panels | `#1a1a1a` / `#1c1c1c` |
| Foreground, variables | `#d7c483` |
| Keywords | `#5f875f` (bold) |
| Functions, types | `#78834b` (types bold) |
| Numbers | `#78824b` |
| Strings | `#685742` |
| Constants, specials | `#bb7744` |
| Titles, errors | `#b36d43` |
| Accent | `#c9a554` |
| Comments | `#666666` |

## Installation

### From the Zed extension gallery

1. Open the command palette and run `zed: extensions`.
2. Search for **Miasma** and click **Install**.
3. Run `theme selector: toggle` and pick **Miasma**.

### Manually

Copy `themes/miasma.json` to `~/.config/zed/themes/` (on macOS too), then pick **Miasma** with
`theme selector: toggle`.

### As a development extension

Clone this repository, run `zed: install dev extension` from the command palette and select the cloned
folder.

To make it your default theme, add this to `settings.json`:

```json
{
  "theme": {
    "mode": "system",
    "dark": "Miasma",
    "light": "Miasma Light"
  }
}
```

## Mapping from Vim

| Vim group | Zed syntax |
|---|---|
| `Normal`, `Identifier` | `variable`, `property`, `variable.parameter` |
| `Keyword`, `Statement` | `keyword`, `label`, `preproc` |
| `Function`, `Type` | `function`, `function.method`, `type`, `attribute` |
| `String` | `string` |
| `Number` / `Boolean` | `number` / `boolean` |
| `Constant`, `Special` | `constant`, `constructor`, `tag`, `string.escape`, `function.builtin` |
| `Delimiter` | `operator`, `punctuation` |
| `Title` | `title` |
| `Comment` | `comment`, `text.literal` |

## Credits

The original colorscheme is © [xero](https://github.com/xero), released under CC0 1.0. Ports to other
apps are listed in the [miasma.nvim extras](https://github.com/xero/miasma.nvim/tree/main/extras).

## License

[MIT](LICENSE)
