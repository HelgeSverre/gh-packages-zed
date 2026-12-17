<p align="center">
  <a href="https://grmlin.org"><img src="docs/grmlin-logo.png" width="140" alt="Grmlin, free and open-source starter kits and tools" /></a>
</p>

<h1 align="center">Zed's Dead</h1>

<p align="center">
  A Zed button for the Omarchy bar: open Zed where you are, and see how it is doing.<br />
  Free and open source (MIT), from <a href="https://grmlin.org">Grmlin</a>.<br />
  Made by <a href="https://github.com/clarkesp">clarkesp</a> on GitHub.
</p>

![Zed's Dead open, showing Zed's memory, CPU, processes, windows and recent projects](preview.png)

**One click opens [Zed](https://zed.dev) beside the window you are in.** A right
click shows everything about it on one screen: memory, CPU, processes, open
windows, recent projects and data on disk.

## Overview

| | |
|---|---|
| **What it does** | Opens Zed on the workspace you are on, finds and moves its windows, and shows its vitals |
| **Who it is for** | Omarchy users who live in the Zed editor |
| **Needs** | Omarchy 4.6 or later, and Zed |
| **Built with** | QML for the Omarchy shell (Quickshell), and shell scripts |
| **Price** | Free. No account, no tracking, no paid version |
| **License** | MIT |

## Install

```sh
omarchy plugin add https://github.com/clarkesp/omarchy-zeds-dead.git --enable
```

A **Z** icon appears on the right of the bar.

## Use

- **Left click:** a new Zed window on the workspace you are on, beside the
  window you are in. If Zed is closed, this starts it, and Zed brings back its
  last windows as it normally does.
- **Right click:** a full-screen drop-down:
  - **Memory, CPU and processes** of Zed and everything it started (language
    servers, agents, terminals), live
  - **Windows:** click one to go to it, or **Bring here** to move it to this
    workspace
  - **Recent projects:** click one to open it here, in a new window
  - **Data on disk:** click a folder to open it

In the drop-down, Enter opens Zed here, Esc closes, and the arrow keys scroll.

For a shortcut, add this to `~/.config/hypr/bindings.lua` with any free keys:

```lua
o.bind("SUPER + ALT + Z", "Zed here", "omarchy-shell io.github.clarkesp.zeds-dead.here open")
```

## Remove

```sh
omarchy plugin remove io.github.clarkesp.zeds-dead
```

That removes the icon from the bar and deletes the plugin. It leaves nothing
else behind.

## What it changes on your system

Nothing. It writes no settings and no files of its own.

- It opens, focuses and moves Zed windows, only when you click.
- Nothing runs while the drop-down is closed. While it is open, it takes a
  read-only snapshot once a second.
- Recent projects come from a temporary copy of Zed's own database, deleted
  right after it is read. Only folder names and dates are read, never your
  code, settings or chats.
- It never goes online and never asks for your password.

## Dependencies

| Needs | For |
|---|---|
| Omarchy 4.6 or later | the bar, Hyprland, and the tools it uses: `bash`, `jq`, `sqlite3`, `hyprctl`, `uwsm-app` |
| [Zed](https://zed.dev) | as `zed` or `zeditor` on your `PATH`, or `~/.local/bin/zed` |

It downloads and adds nothing else.

## Develop

| File | Does |
|---|---|
| `Panel.qml` | the button and the drop-down |
| `zed.sh` | opens, finds and moves Zed windows |
| `collect.sh` | reads what the drop-down shows |
| `Model.js` | turns that into what is shown |

Check a change with `node tests/model.test.mjs` and `omarchy plugin validate .`,
then run `omarchy-restart-shell` to load it. See [AGENTS.md](AGENTS.md).

## More from Grmlin

This tool is made by [clarkesp](https://github.com/clarkesp), the person behind [Grmlin](https://grmlin.org): free, open-source
starter kits for people building software on their own. Everything is MIT
licensed, with no paid tier.

- **[SaaS starter kit](https://grmlin.org)**: a free, open-source SaaS
  boilerplate on React Router, Bun and Tailwind CSS, with auth, billing
  (Stripe, Paddle or Polar), teams and a back office, for a one-person SaaS.
- **[React Native starter kits](https://grmlin.org/react-native-starter-kits)**:
  free Expo app templates for e-commerce, food delivery, fitness, banking,
  travel, meditation, learning and AI chat.
- **UI kits**: [Grmlin UI](https://ui.grmlin.org), React components on Base UI
  and Tailwind CSS in the style of shadcn/ui, and
  [Grmlin React Native](https://react-native.grmlin.org), components for Expo
  and NativeWind.

All the code: [grmlinjs/grmlin-kit-live-n-public](https://github.com/grmlinjs/grmlin-kit-live-n-public).

Other free Omarchy tools:

- [CPU Boss](https://github.com/clarkesp/omarchy-cpu-boss-app): keeps the CPU from hitting 100 °C, with a temperature guard
- [CPU Boss bar widget](https://github.com/clarkesp/omarchy-cpu-boss-plugin): the CPU temperature and power profiles in the Omarchy bar
- [Omarchy Everything](https://github.com/clarkesp/omarchy-everything): the whole machine in one drop-down: vitals, caches, packages
- [Files Double Doc](https://github.com/clarkesp/omarchy-double-doc): two Files windows side by side

## License

The code is [MIT](LICENSE): free to use, change, share and sell.
The Grmlin name, logo and mascot are not part of that license; see
[Grmlin's brand rules](https://github.com/grmlinjs/grmlin-kit-live-n-public/blob/main/TRADEMARKS.md).

Zed is a trademark of Zed Industries. This is an independent tool, not made or
endorsed by them. The projects and numbers in the screenshot are made up.
