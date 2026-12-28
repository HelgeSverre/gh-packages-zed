# Pequod Nautical Themes

> *“Call me Ishmael. Some years ago — never mind how long precisely — having little or no money in my purse, and nothing particular to interest me on shore, I thought I would sail about a little and see the watery part of the world.”*
> — Herman Melville, *Moby-Dick*

Three Moby-Dick-inspired themes for IntelliJ IDEA and other JetBrains IDEs — and for the Zed editor, VS Code and T3 Code: abyssal sea blues, storm greys, weathered brass and rope, bone and ivory scrimshaw, faded parchment charts, lantern amber — and a white whale watching over your editor.

Built as a proper IntelliJ Platform theme plugin (UI theme `.theme.json` + matching editor color schemes), with generated Zed (`zed/themes/pequod.json`), VS Code (`vscode/`) and T3 Code (`t3/themes/`) ports from the same palettes. Reduced-code, full contrast: every syntax color is WCAG ≥ 7:1 against its editor background (Dracula-Colorful-style vivid hues, sea-flavored), tuned for real all-day coding.

## Preview

![Pequod Nautical Themes — palette and code preview](docs/preview.png)

*Rendered preview of all three variants: core palette, a Java sample in each theme's syntax colors, search/selection/error/warning chips, and the coral-to-cyan progress bar. Regenerate with `python3 tools/generate_preview.py` (see [Development](#development)).*

## Screenshots — Pequod in Zed

Real full-window captures of the Zed port ([`zed/themes/pequod.json`](zed/themes/pequod.json)) in Zed 1.33, one per variant. Each shows the same small Rust project with the project panel, active tab, runnable indicator, git gutter and terminal ANSI colours.

**Pequod Night — dark abyssal sea**

![Pequod Night in Zed showing a Rust whaling-log sample](zed/screenshots/pequod-night.png)

**Nantucket Parchment — light sea chart**

![Nantucket Parchment in Zed showing a Rust whaling-log sample](zed/screenshots/nantucket-parchment.png)

**Ahab's Storm — high-contrast storm dark**

![Ahab's Storm in Zed showing a Rust whaling-log sample](zed/screenshots/ahabs-storm.png)

## Variants

| Variant | Style | UI parent | Editor parent | Background art |
|---|---|---|---|---|
| **Pequod Night** | Dark abyssal sea | Darcula | Darcula | Faint whale engraving in editor + chart-whale frame |
| **Nantucket Parchment** | Light sea-chart parchment | IntelliJ (Light) | Default | Faint sepia whale on parchment |
| **Ahab's Storm** | High-contrast storm dark | Darcula | Darcula | None — deliberately plain/calm |

### Pequod Night (dark)

| Token | Hex | Token | Hex |
|---|---|---|---|
| Editor background | `#0D1F2E` | Ink (text) | `#DCE8E4` (13.3:1) |
| Gutter | `#0A1A28` | Ink soft | `#ACC3C6` |
| Panel | `#102636` | Brass (buttons) | `#8C6414` bg / `#D9A441` accent |
| Panel raised | `#17344B` | Sea accent | `#2DD4BF` |
| Line / border | `#22455F` | Chart blue | `#60BAFB` |
| Bone / ivory | `#EDE3C8` / `#F6F0DD` | Buoy coral | `#FF907A` |
| Error / warning / ok | `#FF6B5E` / `#FFE53D` / `#38FA52` | Selection | `#5D11D0` on `#F6F0DD` |
| Caret (bioluminescent cyan) / caret row | `#3DC5FF` / `#132E44` | Line numbers | `#7593A3` |

Syntax (Dracula-Colorful-inspired, sea-flavored — every hue its own color, all ≥7.3:1 on the editor): keywords coral `#FF85BE` bold · strings kelp `#2EFA49` · numbers lantern orange `#FF9147` · comments mist `#95C2C6` italic · doc seafoam `#30E8A5` · types bioluminescent cyan `#21BCFF` · interfaces aqua `#00FFD4` · functions squid violet `#C09DFF` · parameters orchid `#E387FA` · fields chart blue `#82AFFE` · statics ice `#92BDE8` · constants harpoon `#FF8D77` · annotations lantern yellow `#FFE433` · enums lime `#88F924` · operators pearl-cyan `#85D4E0` · punctuation lavender `#B4A3DC` · properties sky `#5BBAFD` · preprocessor magenta `#FD7FD7` · tags `#00FFE6` · attribute names marigold `#FFB726`. Rainbow brackets: coral `{ }`, cyan `[ ]`, violet `( )`.

### Nantucket Parchment (light)

| Token | Hex | Token | Hex |
|---|---|---|---|
| Editor background | `#F8F1DD` | Ink (text) | `#22333E` (11.6:1) |
| Gutter | `#F0E5C6` | Panel / raised | `#F1E7CB` / `#FBF5E4` |
| Line / border | `#BFA87E` | Brass | `#8A5A12` (buttons `#7A4E0E`) |
| Sea-teal | `#0E7C66` | Chart blue | `#035087` |
| Buoy (keyword coral, deep) | `#9C0049` | Error / ok | `#B91C1C` / `#15803D` |
| Selection | `#6212DB` on `#FFF8E6` | Line numbers | `#6E5C3C` |

Syntax: same sea hues deepened for parchment (all ≥7.3:1): keywords `#9C0049` · strings `#025B0E` · numbers `#863600` · comments `#2F5457` · doc `#0D593D` · types `#005377` · interfaces `#00594A` · functions `#5400E6` · parameters `#8409A3` · fields `#0545B4` · statics `#24507C` · constants `#9A1A00` · annotations `#594D00` · enums `#2B5902` · operators `#23555D` · punctuation `#574288` · properties `#035087` · preprocessor `#96046A` · tags `#005950` · attribute names `#6A4700`.

### Ahab's Storm (high contrast)

| Token | Hex | Token | Hex |
|---|---|---|---|
| Editor background | `#04070C` | Ink (text) | `#FFFFFF` (20.2:1) |
| Panel / raised | `#0A121E` / `#12202F` | Brass (buttons) / caret | `#FFC94D` / `#38C3FF` |
| Line / border | `#4A7191` | Selection | `#6612E4` on `#FFFFFF` |
| Chart blue | `#6DC1FE` | Error / ok | `#FF9985` / `#42FA5B` |

Syntax: same hues at maximum vividness (all ≥9.4:1): keywords `#FF8CC2` · strings `#42FA5B` · numbers `#FF9D5C` · comments `#A2C9CD` · doc `#43EAAD` · types `#38C3FF` · interfaces `#14FFD8` · functions `#C5A3FF` · parameters `#E696FB` · fields `#88B3FE` · statics `#A2C7EB` · constants `#FF9985` · annotations `#FFE747` · enums `#93FA38` · operators `#95DAE4` · punctuation `#BDAEE0` · properties `#6DC1FE` · preprocessor `#FD8EDC` · tags `#14FFE8` · attribute names `#FFBE3B`.

## What's inside

- **Full New UI coverage** — tool windows, editor tabs, trees, lists, tables, popups/menus, completion, parameter info, status bar + breadcrumbs, main toolbar, buttons (brass default buttons), inputs, combo boxes, scrollbars, sliders, tabs with coral underline, notifications, tooltips, welcome screen, recent projects, run/debugger panels, VCS log graph, diff/merge, the profiler, and more.
- **Thorough editor schemes** (~180 attributes each) for Java, Kotlin, Python, JavaScript/TypeScript, Rust, Go, JSON, YAML, Markdown, XML/HTML, SQL and generic languages — plus console/ANSI colors (16-color palette + bright variants), diff & merge colors, debugger breakpoint/current-line colors, search highlights, matched-brace, inlay hints, hyperlinks, live templates, and error (wave), warning (wave), weak-warning/info (dotted underline) and deprecated (strikethrough) styles.
- **Original artwork** — the white-whale editor watermark, empty-frame chart art, and plugin icon are generated SVGs (`tools/generate_assets.py`), faint enough to code over. Ahab's Storm ships without background images if you prefer it perfectly plain.
- **Themed details** — coral-to-cyan progress bars, vivid file colors and squid-violet selection, rainbow brackets (coral/cyan/violet), nautical icon tints (`ColorPalette`), amber search-match highlighting, and a lantern-amber TODO chip.

## Install

Requires a JetBrains IDE based on IntelliJ Platform **2024.2 or newer** (builds `242`–`263.*`).

**From a plugin zip:**

1. Download `pequod-theme-1.1.0.zip` from the [v1.1.0 release](https://github.com/WillCraig/pequod-theme/releases/tag/v1.1.0) (or build it with `./gradlew buildPlugin`; the zip lands in `build/distributions/`).
2. In the IDE: **Settings → Plugins → ⚙ (gear) → Install Plugin from Disk…** and select `pequod-theme-1.1.0.zip`.
3. Restart if prompted, then **Settings → Appearance & Behavior → Appearance → Theme** → pick **Pequod Night**, **Nantucket Parchment**, or **Ahab's Storm**. The matching editor color scheme is selected automatically ("… Theme default" entries in the Editor color scheme dropdown).

**For development:**

```bash
./gradlew runIde     # launches a sandbox IDE with the themes installed
./gradlew buildPlugin verifyPlugin
```

### Zed

The same three variants ship for Zed as a generated theme family ([`zed/themes/pequod.json`](zed/themes/pequod.json), schema v0.2.0 — full UI surfaces, syntax captures mapped from the JetBrains schemes, the same console/ANSI palette, diagnostics, diff and search colors):

- **Dev extension:** in Zed's extensions page choose *Install Dev Extension* and select this repo's `zed/` directory, or copy the file to `~/.config/zed/themes/pequod.json` (macOS/Linux) and pick a variant in the theme selector.
- **Distribution:** the Zed extension store requires each extension to live in its own repo, so `zed/` is auto-synced to [WillCraig/pequod-theme-zed](https://github.com/WillCraig/pequod-theme-zed) (a pure export mirror — never edit it by hand) by `.github/workflows/sync-zed-extension.yml`. Palettes are edited only here; CI fails if the generated Zed file is stale.

Two JetBrains details have no Zed equivalent: the whale editor watermark/empty-frame artwork (Zed themes have no background images) and rainbow brackets (Zed has a single bracket capture, colored with the keyword coral).

### T3 Code

The same three variants ship for [T3 Code](https://github.com/pingdotgg/t3code) as a generated theme collection ([`t3/themes/`](t3/themes) — theme file v1, shared collection `pequod-nautical-themes`, plus the Pequod syntax palette mapped onto T3 Code's code/diff token types):

- **Full collection (recommended):** in T3 Code web/desktop open **Settings → Appearance → Add theme** and choose all three files in `t3/themes/` at once (import one at a time in Night → Parchment → Storm order to make Pequod Night the collection's default dark). They group into one **Pequod Nautical Themes** card with **Pequod Night** (dark), **Nantucket Parchment** (light) and **Ahab's Storm** (high-contrast dark) variants; the variant circles pick one. This path also applies the Pequod syntax colors.
- **Server-wide default (environment theme):** from the repo root run `t3 theme set t3/themes/pequod-night.json` (or the `nantucket-parchment.json` / `ahabs-storm.json` path). Current T3 Code environment themes are single themes and do not carry the `collection` grouping or `syntax` block, so use **Add theme** for the full set. See [`t3/README.md`](t3/README.md).

Two JetBrains details have no T3 Code theme equivalent: the whale watermark/frame artwork (imported theme JSON carries no background image) and rainbow brackets (one punctuation color; keyword coral is used, as in the Zed port).

### VS Code

The same three variants ship as a generated VS Code extension ([`vscode/`](vscode) — `package.json` contributing the three color themes, with matching README, preview and icon):

- **Install from a `.vsix`:** build it with `cd vscode && npx @vscode/vsce package --out ../pequod-theme-vscode.vsix` (CI uploads the same package as the `pequod-theme-vscode` artifact), then install via **Extensions → … → Install from VSIX…** or `code --install-extension pequod-theme-vscode.vsix`, and pick **Pequod Night**, **Nantucket Parchment** or **Ahab's Storm** in the color theme picker.
- **Distribution:** both the VS Code Marketplace and Open VSX consume a single `.vsix` packaged straight from this repo, so no mirror repo is needed — unlike Zed. Publishing needs the publisher namespace (`willcraig`) and tokens (human step, see [`docs/PUBLISHING.md`](docs/PUBLISHING.md)); listing on Open VSX also makes the theme appear in T3 Code's built-in theme search.

VS Code themes use TextMate `tokenColors` and semantic token colours mapped from the JetBrains schemes, plus workbench colours and the same console/ANSI palette. Rainbow brackets work here through `editorBracketHighlight` (curly coral, square cyan, round violet). The whale watermark/frame artwork still has no VS Code theme equivalent (themes cannot add editor background images).

## Development

The theme JSON files, editor schemes, artwork and preview are all generated from Python sources — edit the generators, re-run them, rebuild:

```bash
python3 tools/generate_themes.py    # themes/*.theme.json + colors/*.xml (+ contrast report)
python3 tools/generate_zed.py       # zed/themes/pequod.json (same palettes, Zed port)
python3 tools/generate_vscode.py    # vscode/ (VS Code themes + package.json, synced docs)
python3 tools/generate_t3.py        # t3/themes/*.json (same palettes, T3 Code collection)
python3 tools/generate_assets.py    # SVG artwork under src/main/resources/icons/
python3 tools/generate_preview.py   # docs/preview.svg (+ .html; PNG via cairosvg)
./gradlew buildPlugin verifyPlugin
```

Notes for contributors:

- Editor scheme resources are named `*.xml` (not `.icls`): the platform's bundled-scheme loader appends `.xml` to extension paths that don't already end with it.
- Scheme parents must be `Darcula` or `Default` — other builtin scheme names (e.g. "High contrast") don't resolve through `DefaultColorSchemesManager` and break bundled-scheme loading.
- CI (`.github/workflows/build.yml`) runs `buildPlugin` + `verifyPlugin` on every push and pull request, checks that the generated Zed, VS Code and T3 Code outputs match the palettes, and uploads both the plugin zip and the VS Code `.vsix` artifacts.
- Store submission steps and listing details: [`docs/PUBLISHING.md`](docs/PUBLISHING.md).

## License

MIT — see [LICENSE](LICENSE). *Moby-Dick* is in the public domain; all artwork in this repo is original.

*“There she blows! …”*
