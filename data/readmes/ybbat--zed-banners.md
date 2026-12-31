# Zed-Banners
Pads comment banners to a specified fixed width

```cpp
// -- title --------------------------------------------------------------------
```

## Usage
- Code action: on a banner line of wrong length, run code against and pick "Pad banner"
- Completions: start to type "banner" offers completions of the different padding characters
- Format: fixes the padding for each banner in a file*

*Zed only runs one formatter per language unless you list them in your settings. e.g.
```json
"languages": {
  "C++": {
    "format_on_save": "on",
    "formatter": [
      { "language_server": { "name": "clangd" } },
      { "language_server": { "name": "banners-ls" } }
    ]
  }
}
```

## Settings
- `width` - Column width to pad banners to (default `80`). Keep this equal or below your formatter's line limit or they'll probably start to wrap and then fix your banner on each save
- `fill_chars` - Default list of characters that banners are made from (default `["-", "="]`)
