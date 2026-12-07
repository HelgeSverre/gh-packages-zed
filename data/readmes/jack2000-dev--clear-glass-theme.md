# Clear Glass

A clean, glassy macOS-inspired theme family for [Zed](https://zed.dev), pairing **macOS Graphite** monochrome UI chrome with **GitHub Default** light and dark syntax highlighting.

## Variants

- **Clear Glass Light** — Balanced macOS vibrancy with a frosted light sidebar/chrome, subtle hairline borders, and GitHub Light Default syntax colors (with italic comments).
- **Clear Glass Dark** — Smoked dark glass vibrancy with neutral macOS Graphite chrome and GitHub Dark Default syntax colors (with italic comments).

## Recommended Zed Settings

To automatically switch between Light and Dark mode with your macOS appearance, add this to `~/.config/zed/settings.json`:

```json
{
  "theme": {
    "mode": "system",
    "light": "Clear Glass Light",
    "dark": "Clear Glass Dark"
  }
}
```

> **Note:** On macOS, make sure **System Settings -> Accessibility -> Display -> Reduce transparency** is turned off to see the blurred glass window effect.

## Installation

1. Open Zed and open Extensions (`Cmd+Shift+X`).
2. Search for **Clear Glass** and click **Install**.
3. Open the Theme Selector (`Cmd+K Cmd+T`) and select **Clear Glass Light** or **Clear Glass Dark**.

### Local Development

To test locally from source, clone this repository, open Zed's Command Palette (`Cmd+Shift+P`), run **`zed: install dev extension`**, and select this directory.
