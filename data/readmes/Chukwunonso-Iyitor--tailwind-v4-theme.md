# Tailwind V4 for Zed

A pair of editor themes by Robert Iyitor, inspired by the code examples on the Tailwind CSS v4 website. Both use blue for quoted utility classes, slate for attribute names, and pink for tags. Tailwind Dark uses pink for CSS selectors and mint for custom properties. In JSON, pale slate keys stand apart from sky-blue strings.

| Variant | Editor background | Quoted classes | Tags |
| --- | --- | --- | --- |
| Tailwind Dark | Navy `#0F131E` | Sky `#74D4FF` | Pink `#F472B6` |
| Tailwind Light | White `#FFFFFF` | Sky `#0369A1` | Pink `#BE185D` |

## Preview

**Dark mode**

![Tailwind Dark applied to a Next.js dashboard in Zed](assets/tailwind-v4-theme-preview.png)

**Light mode**

![Tailwind Light applied to a Next.js dashboard in Zed](assets/tailwind-v4-theme-preview-light.png)

Both themes also style the terminal, Git changes, and diagnostics. The string color applies to ordinary quoted text as well as class lists.

## Install from source

1. Download or clone this repository.
2. Open Zed’s command palette and run `zed: install dev extension`. Choose the folder containing this README and `extension.toml`.
3. Run `theme selector: toggle`, select **Tailwind Dark** or **Tailwind Light**, and press Return.

## Follow your system appearance

To have Zed switch between Tailwind Light and Tailwind Dark automatically when your system appearance changes, add this to your Zed settings:

```json
{
  "theme": {
    "mode": "system",
    "light": "Tailwind Light",
    "dark": "Tailwind Dark"
  }
}
```

[MIT License](LICENSE)
