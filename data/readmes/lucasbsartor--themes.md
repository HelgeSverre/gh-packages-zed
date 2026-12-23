# Themes

Themes for the tools I use.

## Blood

Near-black, bone white and one red, after the [Blood programming language](https://blood-lang.org). Red marks what matters: the thing you're on, the thing you're about to press and the keywords in your code.

![Blood in T3 Code, dark](blood/t3-code-dark.png)

![Blood in T3 Code, light](blood/t3-code-light.png)

In T3 Code, the panels and buttons keep the stock theme's shapes and spacing, so they should keep up as the app changes. Replies get a little ink, and the more often something shows up, the quieter it is: section headings get a brushed underline, lists stay gray, and the full red stamp is saved for a top-level heading. Rest your mouse on one of your own messages for three seconds.

### Install

**[T3 Code](https://github.com/pingdotgg/t3code):** copy [`blood/t3-code.json`](blood/t3-code.json), then paste it into Settings → Appearance → Add theme. Saving it in the themes folder by hand works too, but T3 Code then skips the code colors.

**[Zed](https://zed.dev):** save [`blood/zed.json`](blood/zed.json) as `~/.config/zed/themes/blood.json`, then pick Blood Dark or Blood Light in the theme selector.

**[Ghostty](https://ghostty.org):** copy the files in [`blood/ghostty`](blood/ghostty) to `~/.config/ghostty/themes`, then add this to your config to follow the system's light or dark mode:

```
theme = light:Blood Light,dark:Blood
```

**[Omarchy](https://omarchy.org) 4.6:** run these from a clone of this repository.

```sh
cp -r blood/omarchy ~/.config/omarchy/themes/blood
omarchy theme set blood
```

Omarchy colors everything else from the same palette, including T3 Code, Neovim and the lock screen.

![A NASA photo of the moon printed in red dots](blood/omarchy/backgrounds/1-blood-moon.png)

![Eleven moons from an eclipse, one of them red](blood/omarchy/backgrounds/2-one-red.jpg)

Both wallpapers are made from photos of the March 2025 eclipse by NASA/Jordan Cochran ([1](https://images.nasa.gov/details/GRC-2025-C-01607), [2](https://images.nasa.gov/details/GRC-2025-C-01605)).

### Colors

| | Dark | Light |
| --- | --- | --- |
| Background | `#090909` | `#fcfaf7` |
| Text | `#f0f0f0` | `#1c1917` |
| Red | `#e62a45` | `#e62a45` |
| Keywords | `#f23652` | `#c01530` |
| Strings and numbers | `#d1bc8c` | `#755600` |
| Types | `#a8a195` | `#6b6255` |

The code colors follow Blood's website. The main red is slightly brighter than theirs, so black text on it is easier to read.

This is a fan theme. It isn't affiliated with Anomaly or NASA.

## License

[MIT](LICENSE)
