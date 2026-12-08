# Marathon Carbon

A dark and light theme for Zed, ported from the
[Marathon Skin for Tern](https://github.com/cr7hibiki/tern-marathon) plugin.

Two ideas carry it:

- **Six-step graphite layering.** Window, active tab, panel, tab bar, title bar
  and status bar each sit on a different step of one neutral ramp, so the
  chrome reads as stacked plates instead of one flat sheet. Zed derives most
  of its intermediate colours, so this layering is what makes the skin
  recognisable at all.
- **A dual signal.** Acid green marks the active element; violet marks
  selection and secondary emphasis. Everything else is graphite and warm
  paper, so colour stays a signal rather than wallpaper.

Both variants use the same 44 syntax captures and 24 terminal ANSI colours as
the Tern plugin, so a buffer, a shell and the rest of the editor agree.

## Variants

| Theme | Appearance | Ground |
| --- | --- | --- |
| **Marathon Carbon** | dark | `#0B0C0D` window, `#0E0F10` editor, `#262A2C` status bar |
| **Marathon Carbon Light** | light | `#F0F1E8` paper, `#F8F9F5` editor, `#DFE0D8` status bar |

## Install

Open **Extensions** (`zed: extensions`) and search for **Marathon Carbon**, or
pick it in the theme selector — `Ctrl+K Ctrl+T` on Windows and Linux,
`Cmd+K Cmd+T` on macOS.

To pin it to dark mode only:

```json
{
  "theme": {
    "mode": "dark",
    "light": "One Light",
    "dark": "Marathon Carbon"
  }
}
```

## Coverage

Both variants set **142 of the 142** keys in the official theme schema, so
nothing silently falls back to a Zed default:

- all UI surfaces, borders, elements and ghost elements;
- `accents`, which Zed reads for buttons, tab indicators and selection chrome;
- 24 terminal ANSI colours plus foreground, bright and dim foreground;
- 44 syntax captures.

Colour choices were contrast-checked against their own backgrounds. Every
syntax colour is at least 4.5:1 on the editor background except `predictive`
(transient ghost text, 3.1:1), and every terminal colour is at least 4.5:1
except the `dim_*` ramp, which is meant to recede.

## What a Zed theme cannot do

Zed themes set colour only. Corner radii, border widths, spacing and
animation are part of Zed's own UI framework and cannot be reached from a
theme file — there is no user stylesheet, and no CSS injection point. The
Marathon plugin's zero-radius geometry, skewed plates and themed motion exist
only in Tern, where plugins can ship CSS. This theme is the colour half.

## Licence

MIT. No game asset, logo, wordmark or font is included; the palette is
original to the Tern plugin.
