# <img src="assets/silkleaf-title.svg" width="218" alt="Silkleaf">

A bamboo grove at three times of day. One color family for VS Code, Zed and iTerm2 on macOS.

[**Download for Mac**](https://github.com/trucht/silkleaf/releases/download/v0.9.0/Silkleaf-Mac-0.9.0.zip) · [Installation](docs/INSTALL.md) · [Release notes](https://github.com/trucht/silkleaf/releases/tag/v0.9.0) · [Design tokens](tokens/silkleaf.tokens.json)

![Silkleaf color preview. Glow, Blush and Hush shown side by side with the same code sample, Git states and terminal colors.](assets/silkleaf.png)

| Theme | Scene | Background | Appearance |
| --- | --- | --- | --- |
| **Glow** | Morning mist, ink and terracotta | `#F4FAFF` | Light |
| **Blush** | Afternoon sun through the leaves | `#445A4E` | Dark |
| **Hush** | Moonlight and fireflies | `#122021` | Dark |

## Try Silkleaf

The [Mac bundle](https://github.com/trucht/silkleaf/releases/download/v0.9.0/Silkleaf-Mac-0.9.0.zip) includes all three themes for each app, a local guide and samples. No build tools are needed.

| App | How to install |
| --- | --- |
| VS Code | Download the [VSIX](https://github.com/trucht/silkleaf/releases/download/v0.9.0/silkleaf-0.9.0.vsix) and run **Extensions: Install from VSIX…**. Press **⌘K**, then **⌘T** and search for **Silkleaf**. |
| Zed | Download the [Zed extension](https://github.com/trucht/silkleaf/releases/download/zed-v0.9.0/Silkleaf-Zed-0.9.0.zip), unzip it and select the `silkleaf-theme` folder in **Install Dev Extension**. [Other install options](docs/INSTALL.md#zed) |
| iTerm2 | Import the three `.itermcolors` files from the Mac bundle under **Settings → Profiles → Colors → Color Presets**. Choose a preset for your profile. |

Download [the offline preview](https://github.com/trucht/silkleaf/releases/download/v0.9.0/Silkleaf-Preview.html) and open it in a browser to compare 58 roles per theme, search by name and copy HEX values. The illustrated scenes appear in the preview only.

This is the **0.9.0 beta**. The VS Code extension ID is `trucht.silkleaf`. If you tried the development build, remove `silkleaf-local.silkleaf` before installing this version. If something looks off, [open an issue](https://github.com/trucht/silkleaf/issues) with the app version, language, variant and a small sample. Remove any private information from screenshots.

## Build with Sprout

Sprout is the command-line tool behind Silkleaf. One template per application generates Glow, Blush and Hush from the same design tokens.

To work on Sprout, use Node.js 22.2 or later. All build and test code uses the Node standard library. No package installation, login or network access is required.

```sh
node bin/sprout.mjs build
node bin/sprout.mjs check
npm test
node bin/sprout.mjs pack
```

Open `dist/Silkleaf-Preview.html` for a color comparison. Open `release/` for the local Mac bundle. On macOS, you can also run `open dist/Silkleaf-Preview.html`. The preview works offline and contains no analytics or external assets.

## CLI

Run commands from this directory with `node bin/sprout.mjs` or `./bin/sprout.mjs`. The executable resolves the project relative to its own location.

| Command | Result |
| --- | --- |
| `list` | Show primary and community ports |
| `build` | Render all ports, color exports and preview |
| `build zed` | Regenerate only Zed, with all three variants |
| `check` | Compare generated files byte for byte and test role mappings and contrast |
| `check vscode` | Verify a single port without writing files |
| `pack` | Rebuild and create a versioned local Mac ZIP |
| `preview` | Write the gallery without building other files |
| `add my-app json` | Create a new port template. Existing folders are protected |
| `render my-theme.conf` | Render an external template into `dist/custom/` |
| `--help` | List commands |

The main tasks are available as `npm run build`, `npm run check` and `npm run pack:mac`. Run a build before checking a fresh source tree. A check reads expected paths. It leaves unrelated output files alone. Mac packages are assembled from the current build in memory, so old files cannot be swept into a release.

## Outputs

| Folder in dist | Contents |
| --- | --- |
| `vscode/` | Local VSIX and unpacked extension with three themes, TextMate rules, semantic tokens and terminal colors |
| `zed/` | One theme family in `silkleaf.json` |
| `iterm2/` | Three sRGB color presets for macOS |
| `neovim/`, `fzf/`, `tmux/`, `starship/` | Existing community examples, three variants each |
| `palette/` | English design tokens, resolved roles, legacy palette, CSS variables and a contrast report |

To style a web preview, include `dist/palette/silkleaf.css`, add `data-silkleaf="hush"` to a parent element and reference `var(--silkleaf-background-base)` or `var(--silkleaf-syntax-keyword)`.

## Zed extension

The [Zed package](packages/zed) contains the manifest, the theme family and its MIT license. Only this directory is covered by [that license](packages/zed/LICENSE). Sprout, the artwork and the other ports are outside its scope.

After editing the Zed template, version or shared colors, run `npm run sync:zed` and commit the resulting changes in `packages/zed/`. Run `npm test` to verify the checked-in theme matches Sprout. Run `npm run pack:zed` to create the standalone extension archive.

## Color contract

The source is [silkleaf.tokens.json](tokens/silkleaf.tokens.json). Every variant has the same 58 roles. A role holds an opaque sRGB color or a reference within that variant. The 17 original palette keys per variant are preserved in the token metadata. `dist/palette/roles.json` contains the resolved values by variant and role. `dist/palette/palette.json` retains the earlier Port Kit format.

Sprout checks the selected syntax and text pairs on the editor, surfaces, active line, selections, hover and Git backgrounds. It checks terminal foreground colors against the base, plus accent, ribbon, search and Git pairs. The minimum ratio is 4.5 for those text pairs and 3 for cursor and focus against the tested backgrounds. The report covers 519 pairs across three variants. It does not simulate every rendering engine, alpha blend, terminal setting or language grammar.

The test suite also fingerprints all 174 approved color assignments. Changing a template cannot silently modify that baseline. See [Contributing](CONTRIBUTING.md) for examples and checks.
