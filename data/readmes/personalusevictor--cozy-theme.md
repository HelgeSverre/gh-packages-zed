<p align="center">
  <img src="assets/memoji.png" alt="" width="96">
</p>
<h1 align="center">Cozy Theme</h1>

<p align="center">A <em>calmer</em> theme for <a href="https://zed.dev">Zed</a>.</p>

![Cozy Mars](assets/screenshots/cozy-mars.png)

## Features

- **Warm, near-neutral backgrounds**: a slightly lighter editor framed by a darker UI
- **Borderless**: panels and tabs are separated by color, not lines
- **One accent**: a soft blue for the cursor, selection, focus and links
- **Subtle highlights**: the active line, matches and hovers use light veils instead of solid blocks
- **Full coverage**: editor, UI, git, diagnostics and terminal

## Variants

| Name | Appearance |
|---|---|
| Cozy Mars | Dark, warm near-neutral backgrounds |
| Cozy Mars (blur) | Dark, warm and translucent with background blur |
| Cozy Moon | Dark, deeper neutral backgrounds |
| Cozy Moon (blur) | Dark, deeper neutral and translucent with background blur |
| Cozy Sun | Light, warm paper-like backgrounds |
| Cozy Sun (blur) | Light, warm and translucent with background blur |
| Cozy Astra | Dark, soft gray night with blur and gentle colors |

More variants are on the way.

## Screenshots

<table>
  <tr>
    <td><strong>Cozy Mars</strong></td>
    <td><strong>Cozy Mars (blur)</strong></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/cozy-mars.png" alt="Cozy Mars"></td>
    <td><img src="assets/screenshots/cozy-mars-blur.png" alt="Cozy Mars (blur)"></td>
  </tr>
  <tr>
    <td><strong>Cozy Moon</strong></td>
    <td><strong>Cozy Moon (blur)</strong></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/cozy-moon.png" alt="Cozy Moon"></td>
    <td><img src="assets/screenshots/cozy-moon-blur.png" alt="Cozy Moon (blur)"></td>
  </tr>
  <tr>
    <td><strong>Cozy Sun</strong></td>
    <td><strong>Cozy Sun (blur)</strong></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/cozy-sun.png" alt="Cozy Sun"></td>
    <td><img src="assets/screenshots/cozy-sun-blur.png" alt="Cozy Sun (blur)"></td>
  </tr>
  <tr>
    <td><strong>Cozy Astra</strong></td>
    <td></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/cozy-astra.png" alt="Cozy Astra"></td>
    <td></td>
  </tr>
</table>

## Installation

1. Open Zed and run `zed: extensions` from the command palette (`Cmd+Shift+P`)
2. Search for **Cozy Theme** and click **Install**
3. Run `theme selector: toggle` (`Cmd+K Cmd+T`) and pick the variant you like most

### From source

```bash
git clone https://github.com/personalusevictor/cozy-theme.git
```

Then run `zed: install dev extension` and select the cloned folder.

## Credits

Syntax colors are based on [Min Theme](https://github.com/miguelsolorio/min-theme) by Miguel Solorio.

## License

[MIT](LICENSE)
