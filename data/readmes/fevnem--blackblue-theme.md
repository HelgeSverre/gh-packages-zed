<div align="center">

# BlackBlue Theme

**A deep blue-black dark theme for [Zed](https://zed.dev), ported pixel-for-pixel from Trae IDE's Deep Blue palette.**

[![License: MIT](https://img.shields.io/badge/license-MIT-387bff?style=flat-square)](LICENSE)
[![Zed theme schema](https://img.shields.io/badge/zed%20theme-v0.2.0-82d99f?style=flat-square)](https://zed.dev/schema/themes/v0.2.0.json)
[![Tested on Zed 1.33](https://img.shields.io/badge/tested%20on-Zed%201.33-d1d3db?style=flat-square)](https://zed.dev)

![BlackBlue Theme running in Zed](previews/overview.png)

</div>

## Why BlackBlue

- **Exact Trae Deep Blue palette** — `#181d27` editor, `#232a35` chrome, `#17191a` tab strip, `#2b3340` status bar, `#282b3a` active line.
- **Complete** — all 142 Zed theme style keys are defined, so no surface falls back to defaults.
- **Deep syntax highlighting** — 72 syntax styles, including sub-captures such as `property.json_key`, `property.name` and `title.markup`.
- **Trae feel** — white cursor, `#3579ff47` selection, `#387bff` accent; pink YAML keys, mint strings, lavender numbers, purple keywords, orange functions, cyan types.
- Dark-only and distraction-free, built for long sessions.

## More previews

| TypeScript | Python |
| :---: | :---: |
| [![TypeScript syntax in Zed](previews/typescript.png)](previews/typescript.png) | [![Python syntax in Zed](previews/python.png)](previews/python.png) |

## Install

### 1 · Dev extension (works today)

1. Clone or download this repository:

   ```sh
   git clone https://github.com/fevnem/blackblue-theme.git
   ```

2. Open Zed → `zed: extensions` → **Install Dev Extension** → select the `blackblue-theme` folder.
3. Run `theme selector: toggle` (`ctrl-k ctrl-t`) and choose **BlackBlue Theme**.

### 2 · Local theme file (single file)

Copy [`themes/blackblue-theme.json`](themes/blackblue-theme.json) into:

| OS | Folder |
| --- | --- |
| Linux / macOS | `~/.config/zed/themes/` |
| Windows | `%APPDATA%\Zed\themes\` |

Restart Zed, then select **BlackBlue Theme** from the theme selector.

### 3 · Zed extension store

Listing in the Zed registry happens through [zed-industries/extensions](https://github.com/zed-industries/extensions). Once it is live: open `zed: extensions`, search for **BlackBlue Theme**, install, and select it.

### Pin in settings.json

```json
{
  "theme": {
    "mode": "dark",
    "dark": "BlackBlue Theme",
    "light": "BlackBlue Theme"
  }
}
```

## Palette

### Surfaces

| Role | Color |
| --- | --- |
| Editor, panels, sidebar | `#181d27` |
| Title bar, toolbar | `#232a35` |
| Tab strip | `#17191a` |
| Status bar | `#2b3340` |
| Active line | `#282b3a` |
| Menus, popovers | `#2e3743` |
| Focus border, accent | `#387bff` |
| Selection | `#3579ff47` |
| Cursor | `#ffffff` |

### Syntax

| Token | Color |
| --- | --- |
| Keys (YAML), tags | `#f2858c` coral |
| Strings, values | `#82d99f` mint |
| Numbers | `#f48cca` lavender-pink |
| Keywords, storage | `#b38cff` purple |
| Functions | `#f29d79` orange |
| Types, classes | `#81cfe0` cyan |
| Variables | `#ded47e` khaki |
| Constants, booleans | `#80bbff` blue |
| Comments | `#737780` slate |
| Operators, punctuation | `#d5d8e0` / `#d1d3db` |

## Repository layout

```text
blackblue-theme/
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── LICENSE
├── README.md
├── extension.toml
├── previews/
│   ├── overview.png
│   ├── typescript.png
│   └── python.png
└── themes/
    └── blackblue-theme.json
```

## Details

- **Extension ID** `blackblue-theme` · **Extension name** BlackBlue Theme
- **Theme family** `BlackBlue` · **Theme** BlackBlue Theme (dark)
- Built for the Zed theme schema `v0.2.0`; verified in Zed 1.33.0.
- The palette comes from Trae IDE's bundled **Deep Blue** theme. Syntax colors are mapped from its TextMate scopes to Zed's tree-sitter captures.

## Credits & license

Palette ported from Trae IDE's Deep Blue theme. Not affiliated with or endorsed by Trae or Zed Industries.

[MIT](LICENSE) © fevnem
