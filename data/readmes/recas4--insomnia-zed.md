# Insomnia for Zed

A dark, almost monochrome theme with blue accents.

<img width="3440" height="2314" alt="image" src="https://github.com/user-attachments/assets/9b19202b-b9bb-40a8-bd91-4e8311f0f27b" />


## Variants

| Theme             | Description                                |
| ----------------- | ------------------------------------------ |
| **Insomnia**      | Solid background, the original look        |
| **Insomnia Blur** | Blurred, translucent window (~80% opacity) |

The Blur variant uses one tinted base layer with fully transparent
areas on top, so the editor, sidebar, tabs and terminal all look the same.
It works on macOS and Windows.

## Installation

1. Open the Extensions page (`cmd-shift-x` / `ctrl-shift-x`)
2. Search for **Insomnia** and install it
3. Open the theme selector (`cmd-k cmd-t` / `ctrl-k ctrl-t`) and pick a variant

Or set it in your `settings.json`:

```json
"theme": {
  "mode": "system",
  "light": "One Light",
  "dark": "Insomnia"
}
```

## Recommended settings

The theme uses italics a lot (strings, types, comments), so a font with nice
italics fits best, e.g. Cascadia Code or Maple Mono.

```json
"buffer_font_family": "Cascadia Code",
"buffer_font_features": { "calt": true },
"inlay_hints": { "enabled": true }
```

## License

[MIT](LICENSE)
