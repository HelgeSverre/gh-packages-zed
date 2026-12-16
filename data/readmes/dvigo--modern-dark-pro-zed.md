# 🎨 Modern Dark Pro for Zed

<div align="center">
  <img src="images/icon.png" alt="Modern Dark Pro Icon" width="150" height="150"/>

  <p>
    <strong>A clean, high-contrast dark theme family for <a href="https://zed.dev/">Zed</a> — Monokai, Night &amp; Dracula.</strong>
  </p>

  <p>
    <a href="https://dvigo.github.io/modern-dark-pro-zed/"><strong>🌐 Live Interactive Preview</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/dvigo/modern-dark-pro-zed/releases/latest"><strong>⬇️ Download v1.1.4</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/dvigo/modern-dark-pro"><strong>VSCode Edition</strong></a>
  </p>

  ![Modern Dark Pro](https://img.shields.io/badge/version-1.1.4-blue.svg)
  ![Zed](https://img.shields.io/badge/Zed-Schema%20v0.2.0-brightgreen.svg)
  ![License](https://img.shields.io/badge/License-MIT-green.svg)
</div>

## ⚡ Quick Install

**macOS / Linux:**
```bash
mkdir -p ~/.config/zed/themes && curl -fsSL https://github.com/dvigo/modern-dark-pro-zed/releases/latest/download/modern-dark-pro.json -o ~/.config/zed/themes/modern-dark-pro.json
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "$env:APPDATA\Zed\themes" | Out-Null
Invoke-WebRequest -Uri "https://github.com/dvigo/modern-dark-pro-zed/releases/latest/download/modern-dark-pro.json" -OutFile "$env:APPDATA\Zed\themes\modern-dark-pro.json"
```

Zed hot-reloads `~/.config/zed/themes/` automatically — press `Cmd+K Cmd+T` (or `Ctrl+K Ctrl+T`) to choose your variant.

## 🎨 Variants

All three dark variants ship inside a single theme family (`themes/modern-dark-pro.json`) with complete **Zed Schema v0.2.0** support (all 142 style properties: UI chrome, editor, panels, tabs, Git status, diagnostics, rainbow bracket `accents`, multiplayer `players`, terminal ANSI, and Tree-sitter syntax scopes):

| Variant | Editor / UI Surface | Syntax Palette | Best For |
| --- | --- | --- | --- |
| **Modern Dark Pro - Monokai** | Pure black (`#000000`) + `#007acc` status bar | Vibrant classic Monokai (`#f92672`, `#a6e22e`, `#e6db74`, `#66d9ef`) | Maximum contrast & OLED displays |
| **Modern Dark Pro - Night** | Pure black (`#000000`) + `#007acc` status bar | Sleek Night/Material (`#c792ea`, `#82aaff`, `#c3e88d`, `#ffcb6b`) | Long, low-light coding sessions |
| **Modern Dark Pro - Dracula** | Dracula (`#282a36` / `#21222c` / `#191a21`) | Signature Dracula (`#ff79c6`, `#50fa7b`, `#f1fa8c`, `#bd93f9`) | Rich dark surfaces with vibrant accents |

See [COLORS.md](COLORS.md) for the complete color reference or try the **[Live Interactive Preview](https://dvigo.github.io/modern-dark-pro-zed/)**.

## 📦 Other Installation Methods

### Dev Extension in Zed

1. Clone this repository:
   ```bash
   git clone https://github.com/dvigo/modern-dark-pro-zed.git
   ```
2. Open **Zed**
3. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
4. Run **`zed: install dev extension`**
5. Select the `modern-dark-pro-zed` directory

### Local Install Script

```bash
git clone https://github.com/dvigo/modern-dark-pro-zed.git
cd modern-dark-pro-zed
./install.sh
```

## 🚀 Usage

Open the Theme Selector (`Cmd+K Cmd+T` / `Ctrl+K Ctrl+T` or `theme selector: toggle`) and select:
- **Modern Dark Pro - Monokai**
- **Modern Dark Pro - Night**
- **Modern Dark Pro - Dracula**

Or configure it directly in `~/.config/zed/settings.json`:

```json
{
  "theme": {
    "mode": "dark",
    "dark": "Modern Dark Pro - Monokai",
    "light": "One Light"
  }
}
```

## 🖼️ Previews

### Monokai Variant
![Modern Dark Pro Monokai (JS)](images/modern-dark-monokai_example_js.png)
![Modern Dark Pro Monokai (Python)](images/modern-dark-monokai_example_py.png)
![Modern Dark Pro Monokai (Rust)](images/modern-dark-monokai_example_rs.png)

### Night Variant
![Modern Dark Pro Night (JS)](images/modern-dark-night_example_js.png)
![Modern Dark Pro Night (Python)](images/modern-dark-night_example_py.png)
![Modern Dark Pro Night (Rust)](images/modern-dark-night_example_rs.png)

### Dracula Variant
![Modern Dark Pro Dracula (JS)](images/modern-dark-dracula_example_js.png)
![Modern Dark Pro Dracula (Python)](images/modern-dark-dracula_example_py.png)
![Modern Dark Pro Dracula (Rust)](images/modern-dark-dracula_example_rs.png)

## 🎯 Recommended Zed Settings

```json
{
  "theme": "Modern Dark Pro - Monokai",
  "buffer_font_family": "JetBrains Mono",
  "buffer_font_size": 13,
  "buffer_line_height": "comfortable",
  "buffer_font_features": {
    "calt": true
  },
  "colorize_brackets": true,
  "indent_guides": {
    "enabled": true,
    "coloring": "indent_aware"
  },
  "cursor_blink": true
}
```

## 🌍 Also Available For

- **Zed** (this repository) — [Live Preview](https://dvigo.github.io/modern-dark-pro-zed/)
- **VSCode** — [dvigo/modern-dark-pro](https://github.com/dvigo/modern-dark-pro)

## 🤝 Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) and [DEVELOPMENT.md](DEVELOPMENT.md) for guidelines.

## 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes.

## 📄 License

MIT License — see [LICENSE](LICENSE).

## 👨‍💻 Author

**dvigo**
