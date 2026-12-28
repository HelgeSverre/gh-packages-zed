<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-blood-dark.svg">
    <img alt="blood-theme" src="images/logo-blood-light.svg" width="440">
  </picture>
</h1>

<p align="center"><b>Same blood. Every app.</b></p>

<p align="center">
  The original look of the <a href="https://blood-lang.org">Blood</a> language, for your editor, your terminal and your agents.
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#themes">Themes</a> &nbsp;·&nbsp;
  <a href="CONTRIBUTING.md">Add an app</a>
</p>

https://github.com/user-attachments/assets/e0fee0da-defa-4535-ab51-91b5d3c5f0d5

## Install

### With an agent

Paste this into Claude Code, Codex, opencode or any other coding agent:

```text
Install the Blood theme for my apps: https://github.com/orls0xF/blood-theme
Follow its README and ask me which apps and which variant I want.
```

### By hand

Get the files with `git clone https://github.com/orls0xF/blood-theme`, then find your app. Its name links to its files.

<!-- install tables: written by `blood run -- build` from targets/ -->

#### Agents

| App | How to install |
|---|---|
| [Claude Code](themes/agents/claude-code) | Copy the .json files to ~/.claude/themes, then `/theme`. It leaves the terminal background alone, so use the terminal theme too |
| [Kilo CLI](themes/agents/kilo) | Copy the .json files to ~/.config/kilo/themes, then `/themes` |
| [opencode](themes/agents/opencode) | Copy the .json files to ~/.config/opencode/themes, then `/themes`. Needs opencode 2 |
| [Pi](themes/agents/pi) | Copy the .json files to ~/.pi/agent/themes, then `/settings` > Theme |
| [T3 Code](themes/agents/t3code) | Settings > Appearance > Create theme > import one of the .json files, or `t3 theme set blood.json` |

#### Editors

| App | How to install |
|---|---|
| [Neovim](colors) | Add this repository to your plugin manager, then `:colorscheme blood-dark` |
| [Vim](colors) | Copy the .vim files to ~/.vim/colors, then `set termguicolors` and `colorscheme blood-dark` in ~/.vimrc |
| [Sublime Text](themes/editors/sublime) | Copy the .tmTheme files to Packages/User (Preferences: Browse Packages), then UI: Select Color Scheme |
| [Codex CLI](themes/editors/sublime) | Copy the .tmTheme files to ~/.codex/themes, then `/theme` |
| [bat, delta](themes/editors/sublime) | Copy the .tmTheme files to `$(bat --config-dir)/themes`, run `bat cache --build`, then `bat --theme=blood-dark` |
| [tree-sitter CLI](themes/editors/tree-sitter) | Put the `theme` object of a blood-* file in ~/.config/tree-sitter/config.json |
| [VS Code](themes/editors/vscode) | Run `code --install-extension orls0xF.blood-theme`, or search Blood Theme in Extensions, then Preferences: Color Theme |
| [Cursor, Windsurf, VSCodium](themes/editors/vscode) | Download theme.vsix from the [latest release](https://github.com/orls0xF/blood-theme/releases/latest), then Extensions: Install from VSIX |
| [Zed](themes/editors/zed) | Coming to the Zed extensions ([waiting for approval](https://github.com/zed-industries/extensions/pull/8802)). Until then: copy themes/blood.json to ~/.config/zed/themes, then `theme selector: toggle` |

#### Terminals

| App | How to install |
|---|---|
| [Alacritty](themes/terminals/alacritty) | Copy the blood-* files to ~/.config/alacritty, then set `general.import = ["~/.config/alacritty/blood-dark.toml"]` in alacritty.toml |
| [Ghostty](themes/terminals/ghostty) | Coming to the themes built into Ghostty ([waiting for approval](https://github.com/mbadolato/iTerm2-Color-Schemes/pull/980)). Until then: copy the blood-* files to ~/.config/ghostty/themes, then set `theme = blood-dark` |
| [iTerm2](themes/terminals/iterm2) | Settings > Profiles > Colors > Color Presets > Import, choose a blood-* file, then pick it in the same menu |
| [kitty](themes/terminals/kitty) | Copy the blood-* files to ~/.config/kitty/themes, then run `kitten themes` and pick Blood Dark |
| [Warp](themes/terminals/warp) | Copy the blood-* files to ~/.warp/themes (macOS) or ~/.local/share/warp-terminal/themes (Linux), then Settings > Appearance > Themes |
| [WezTerm](themes/terminals/wezterm) | Copy the blood-* files to ~/.config/wezterm/colors, then set `config.color_scheme = 'blood-dark'` |
| [Windows Terminal](themes/terminals/windows-terminal) | Copy blood.json to `%LOCALAPPDATA%\Microsoft\Windows Terminal\Fragments\blood-theme`, restart, then Settings > the profile > Appearance > Color scheme |

<!-- end of install tables -->

## Themes

| | |
|---|---|
| ![Blood Dark](images/blood-dark.svg) | ![Blood Black](images/blood-black.svg) |
| **Blood Dark**: the original Blood look | **Blood Black**: the same look on pure black, for OLED screens |
| ![Blood Soft](images/blood-soft.svg) | ![Blood Light](images/blood-light.svg) |
| **Blood Soft**: the same look with more contrast | **Blood Light**: the same look on white |

### Components and semantic colors

Components like `<MyButton>` have their own color, so you can tell them from HTML tags such as `<button>`. This works for React, Solid, Vue, Svelte and Astro.

The themes also have colors for semantic highlighting, where the language server tells the editor what each name is. It works for every language whose server supports it:

| Editor | How to turn it on |
|---|---|
| Zed | `"semantic_tokens": "combined"` in settings.json |
| VS Code | `"editor.semanticHighlighting.enabled": true` in settings.json. Vue components need it |
| Neovim | Already on when a language server is running |

## How it works

Every color is written once and has a role, such as `syntax.keyword` or `surface.selected`. A small engine
in [Blood](https://github.com/anomalyco/blood) puts the roles into each app's own file, so all apps change together.
It refuses a palette whose text is too hard to read.

| Folder | What it holds |
|---|---|
| [spec/](spec) | The design: roles, the colors that fill them, and which piece of code gets which role |
| [targets/](targets) | One folder per theme format: the app's own file with role names where the colors go |
| [src/](src) | The engine that combines the two |
| [themes/](themes), [colors/](colors), [images/](images) | The result. Generated, never edited, except the screenshots `images/vscode-*.png` |
| [film/](film) | The film above, also written in Blood |

## Credits

The colors come from [blood-lang.org](https://blood-lang.org). Dark and Black use them as they are, Black on a pure
black background.

Soft and Light make some of them lighter or darker, so that they stay easy to read. The engine computes those
([src/derive.blood](src/derive.blood)). It keeps the hue, using the [Oklab](https://bottosson.github.io/posts/oklab/)
color space by Björn Ottosson, and sets the lightness by the
[WCAG contrast ratio](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html).

The code is under the [MIT license](LICENSE).

This is a community project. It is not made, endorsed or supported by Anomaly or the Blood project.
