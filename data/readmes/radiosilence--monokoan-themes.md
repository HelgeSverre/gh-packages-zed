# Monokoan

A dark and a light theme for [Zed](https://zed.dev) and Herdr: the hues and arrangement of Monokai Pro, a little less saturated, on the plain greys of [kōan](https://koan.rocks), with kōan's mint for the green, the cursor and the accent.

![The same Rust file in the dark theme and in the light one](docs/monokoan.png)

## Zed

```sh
curl -fsSL --create-dirs -o ~/.config/zed/themes/monokoan.json \
  https://raw.githubusercontent.com/radiosilence/monokoan-themes/main/themes/monokoan.json
```

Restart Zed, open the theme selector (`cmd-k cmd-t`) and choose **monokoan dark** or **monokoan light**. To have it follow the system, set both in `settings.json`:

```json
"theme": { "mode": "system", "dark": "monokoan dark", "light": "monokoan light" }
```

The repository is also a Zed extension. Clone it and pass its directory to `zed: install dev extension` in the command palette.

## Herdr

```sh
for t in monokoan monokoan-light; do
  curl -fsSL --create-dirs -o ~/.config/herdr-app/themes/$t.json \
    https://raw.githubusercontent.com/radiosilence/monokoan-themes/main/herdr/$t.json
done
herdr-app do app.theme --name monokoan
```

## Colours

| | Dark | Light | In code |
|---|---|---|---|
| Ground | `#2a2a2a` | `#fafafa` |  |
| Text | `#e2e2e2` | `#2a2a2a` | variables, properties |
| Red | `#f9688a` | `#c82d61` | keywords, operators, tags |
| Orange | `#f79b6e` | `#c04108` | parameters |
| Yellow | `#fcd973` | `#a65700` | strings |
| Mint | `#7dd3a7` | `#1f7a50` | functions |
| Cyan | `#81dbe6` | `#007792` | types, attributes |
| Purple | `#ab9eed` | `#7058be` | numbers, constants |
| Grey | `#9e9e9e` | `#666666` | comments, punctuation |

Every one has at least 4.5:1 on its ground. Line numbers, and names that are disabled, hidden or ignored, are fainter.

The terminals follow Monokai Pro in giving orange the place of blue.

## Changing them

The theme files are generated. Edit the palettes in `build.py` and run `python3 build.py`, which needs nothing but Python and refuses text that is too faint.

## Licence

MIT. Not affiliated with Monokai Pro.
