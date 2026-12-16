# zed-setup

A clean, JetBrains-like [Zed](https://zed.dev) setup for **Windows 11 + WSL**, with **all AI
features turned off**, nothing that needs a Zed account, and a `zed` terminal command for
switching projects fast. One command sets it all up.

The core works for any language. Language-specific extras (tools, checker tuning, debugger
setups) live in [language modules](languages/README.md). Today there is one, [Python / Django](languages/python/README.md);
adding your language is a small, self-contained contribution.

> **Platform:** Windows 10/11 with WSL 2. On macOS and Linux most settings work if you copy them
> by hand. See [Compatibility](#compatibility).

> **Using Claude Code?** Open this folder in it and say *"set up Zed from this repo"*.
> [`CLAUDE.md`](CLAUDE.md) gives it the runbook and the checks for each step.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Languages](#languages)
- [Compatibility](#compatibility)
- [What's in this repo](#whats-in-this-repo)
- [Keeping it up to date](#keeping-it-up-to-date)
- [Uninstall](#uninstall)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Features

- **JetBrains look:** Islands theme, New UI file icons, JetBrains Mono font
- **No AI, no account, no telemetry:** plus no sign-in, collaboration or call buttons, no minimap
- **Terminal-first navigation:** `zed my-app` switches the Zed window to a project from a WSL terminal (Tab completes names)
- **Global show/hide hotkeys:** type hints, inline errors and git blame, for all files at once
- **Code review helpers:** bookmarks to mark a flow through the code, fold everything in one keystroke
- **Project recipes on hotkeys:** test / logs / restart through the project's [`just`](https://just.systems) recipes
- **Cheat sheet:** all useful shortcuts, opened with `Ctrl+Alt+/`
- **Common file types:** `.env`, Docker, TOML, SQL, Nginx, HCL, `.gitlab-ci.yml`, logs, CSV, INI and more, installed automatically

## Quick start

You need Windows 10/11 and [WSL 2](https://learn.microsoft.com/windows/wsl/install) with a Linux distro
(the setup tells you what to run if it's missing).

```powershell
git clone https://github.com/rakh1mbayev/zed-setup.git
```
```powershell
cd zed-setup
```
```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

`setup.ps1` checks each piece, installs what's missing (asking first) and skips what's done, so it's
safe to run again:

```
Zed           OK  1.32.0
Git           OK  2.47.1.windows.1
WSL           OK  Ubuntu-24.04 (python3 found)
Font          OK  JetBrains Mono installed
Zed config    your files differ: settings.json, keymap.json
    Replace them with this setup? (backups: <name>.bak in ...\AppData\Roaming\Zed) [y/N]: y
Zed config    OK  written to ...\AppData\Roaming\Zed (2 files)
zed command   OK  installed in Ubuntu-24.04 (~/.local/bin/zed)
```

It **asks before replacing your Zed settings** and keeps the old files as `*.bak`.
Use `-Yes` to answer yes to everything, or `-Distro <name>` for a WSL distro other than your default.
No admin rights or PATH changes are needed.

Then:

1. **Restart Zed fully:** `Ctrl+Q` (closing the window keeps it running), then open it. It installs the theme and extensions.
2. **Tell `zed` where your projects are:** in a **new** WSL terminal, `cd ~/projects && zed add`. Now `zed <project>` works from anywhere.
3. **Set up your language:** see [Languages](#languages), e.g. [Python / Django](languages/python/README.md) for ty, Ruff and `.venv`.

## Usage

### Open and switch projects from the terminal (WSL)

**Set up once:** go to the folder that holds your projects and run `zed add`. Every folder inside it
then opens by name. Add as many folders as you like. For a single project elsewhere, make a
shortcut: `zed alias api ~/work/api-gateway`.

| Command | Does |
|---|---|
| `zed my-app` | **Switch** the current Zed window to my-app. Tab completes names. |
| `zed -n my-app` | Open it in a **new** window instead |
| `zed` | Switch to the folder you're in |
| `zed ~/code/other` | Switch to any folder |
| `zed src/app.py:42` | Open a file at line 42, in the project that contains it |
| `zed add [folder]` | Add a folder that holds projects (default: the one you're in) |
| `zed alias <name> [path]` | Make a shortcut name for one exact folder (default: the one you're in) |
| `zed remove <name or folder>` | Remove a shortcut or an added folder |
| `zed list` | Show your shortcuts, added folders and their projects |
| `zed edit` | Open the projects file in Zed to edit it by hand |
| `zed info` | Versions, where things are, saved projects, and a health check with fixes |
| `zed update` | Pull the latest version of your clone and reinstall the `zed` command |
| `zed run <recipe>` | Run a `just` recipe for the project you're in (what the task hotkeys use) |
| `zed help` | Show all commands |

**Where `zed my-app` looks, in order:** `./my-app` in the current folder, then a shortcut named
`my-app`, then `my-app` inside each added folder. If nothing matches, it lists every place it
checked and suggests close names. Everything is saved in `~/.config/zed-wsl/projects`, a plain text file.

**Switching** replaces the project in the Zed window already connected to WSL; your tabs are saved
per project and come back when you return. Zed 1.32 can't show WSL projects side by side in one
window, so use `-n` to keep two open at once.

### Hotkeys added by this setup

| Hotkey | Action |
|---|---|
| `Ctrl+Alt+/` | Open the shortcuts cheat sheet (`Ctrl+Shift+V` in it for the formatted view) |
| `Ctrl+Alt+H` | Show / hide type hints in all files |
| `Ctrl+Alt+D` | Show / hide error text at the end of lines in all files |
| `Ctrl+Alt+G` | Show / hide git blame on the current line in all files |
| `Ctrl+Alt+[` | Fold all classes, functions and blocks in the current file, or unfold all |
| `Ctrl+Alt+K` | Add / remove a bookmark on this line (to follow a flow in code review) |
| `Ctrl+Alt+N` / `Ctrl+Alt+P` | Next / previous bookmark in the file |
| `Ctrl+Alt+L` / `Ctrl+Alt+Shift+K` | List all bookmarks / remove all bookmarks |
| `←` in the file tree | Close a folder and all folders inside it (`Alt+click` with the mouse) |
| `Ctrl+Alt+T` / `Ctrl+Alt+O` / `Ctrl+Alt+Shift+R` | `just test` / `just logs` / `just restart` for the open project |
| `Ctrl+Shift+R` | Re-run the last task |

Language modules may add more (Python: `Ctrl+Alt+Shift+F` runs `just ruff`). Everything else is
Zed's default; `Ctrl+K Ctrl+S` shows and searches every shortcut.

### Project recipes (`just`)

The recipe hotkeys run `zed run <recipe>` in the open WSL project. It uses the project's own
`justfile` if there is one. If your projects share one Justfile that takes the project name as an
argument (common with Docker-based dev setups), add this line with `zed edit`:

```
justfile /home/you/work/devtools/Justfile
```

Then `Ctrl+Alt+T` in project `api` runs `just -f /home/you/work/devtools/Justfile test api`.
Change which recipes the hotkeys run in `tasks.json`.

## Languages

The core setup is language-neutral. Each language module documents its tools and owns clearly
marked parts of `settings.json`:

```jsonc
// ===== Python =====
...
// ===== end Python =====
```

You get all modules by default; they're harmless if you don't use that language. To drop one,
delete its marked parts from your `settings.json` (and `tasks.json`).

| Module | What you get |
|---|---|
| [Python / Django](languages/python/README.md) | ty + Ruff (using the project's own config), Django templates and snippets, debugger setups, `.venv` steps |

Want to add a language? See [languages/README.md](languages/README.md).

## Compatibility

| Part | Windows + WSL | macOS | Linux |
|---|:---:|:---:|:---:|
| `config/settings.json` (look, extensions, languages) | ✅ | ✅ | ✅ |
| `config/keymap.json` hotkeys | ✅ | ⚠️ ¹ | ⚠️ ¹ |
| Show/hide hotkeys (`Ctrl+Alt+H` / `D` / `G`) | ✅ | ⚠️ ² | ⚠️ ² |
| Recipe hotkeys (`zed run`) | ✅ WSL projects | ❌ | ❌ |
| `zed` terminal command | ✅ inside WSL | ❌ ³ | ❌ ³ |
| `setup.ps1` and `scripts/` | ✅ | ❌ | ❌ |
| `config/shortcuts.md` key names | ✅ | ⚠️ macOS uses `Cmd` | ✅ |

¹ Keys work; the cheat sheet link needs a real path: replace `__ZED_DIR__` with `~/.config/zed`.
² In `tasks.json`, set each toggle task's `command` to `python3` and `args` to `["~/.config/zed/toggle-setting.py", "inlay"]` (or `diagnostics` / `blame`).
³ Not needed: Zed's own `zed` command opens folders there.

**macOS / Linux by hand:** install Zed and JetBrains Mono, copy the files in `config/` to `~/.config/zed/`,
apply ¹ and ², delete the recipe and `save to repo` tasks, then restart Zed.

## What's in this repo

| Path | What it is |
|---|---|
| `setup.ps1` | One-command setup (Windows) |
| `config/` | The Zed config: `settings.json`, `keymap.json`, `tasks.json`, `shortcuts.md`, `toggle-setting.py`. Copied to `%APPDATA%\Zed\` |
| `wsl/` | The `zed` command, its Tab completion, and `install.sh` that puts them in `~/.local/bin/` |
| `scripts/` | `install-font.ps1`, `sync-from-zed.ps1` (live config → repo), `common.ps1` (shared helpers) |
| `languages/` | Language modules: docs and per-project files (e.g. debugger setups) |
| `CLAUDE.md` | Setup and maintenance instructions for Claude Code |

The files in `config/` use placeholders (`__ZED_DIR__`, `__DISTRO__`, ...) instead of anyone's
paths. `setup.ps1` fills them in; `sync-from-zed.ps1` puts them back.

## Keeping it up to date

- **Get new versions:** `zed update` in WSL. It pulls your clone and reinstalls the `zed` command.
  If the Zed config changed, it tells you; run `setup.ps1` to apply it (it asks before replacing anything).
- **Keep your own changes:** fork this repo and clone your fork. After changing settings in Zed,
  run the task **`zed-setup: save to repo`** (`Shift+Alt+T`) to copy them into your clone, then commit.
  It turns your paths back into placeholders and leaves out Zed's list of your recent WSL projects.

## Uninstall

Restore the backups `setup.ps1` made:

```powershell
foreach ($f in 'settings.json','keymap.json','tasks.json') { if (Test-Path "$env:APPDATA\Zed\$f.bak") { Copy-Item "$env:APPDATA\Zed\$f.bak" "$env:APPDATA\Zed\$f" -Force } }
```

Or delete `%APPDATA%\Zed\settings.json` for Zed's defaults. In WSL: `rm ~/.local/bin/zed ~/.local/share/bash-completion/completions/zed`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `setup.ps1` "cannot be loaded because running scripts is disabled" | Run it as shown: `powershell -ExecutionPolicy Bypass -File .\setup.ps1` |
| Extensions or theme didn't appear | Zed installs them only on start. Quit with `Ctrl+Q` and reopen, or install them from `zed: extensions`. |
| Something about `zed` seems off | Run `zed info`: its **Check** section lists problems with the fix for each. |
| `zed: project '...' not found` | It lists where it looked. Run `zed add` in the folder that holds your projects, or `zed alias <name> <path>`. |
| `zed: command not found` in WSL | Open a new terminal after setup. Or rerun `setup.ps1`. |
| Recipe hotkeys fail | Read the message in the terminal: no `just`, no Justfile, or no such recipe. See [Project recipes](#project-recipes-just). |
| Show/hide hotkeys do nothing | WSL needs `python3`. Wrong distro? Rerun `setup.ps1 -Distro <name>`. |
| Font looks wrong | Rerun `setup.ps1` (it installs the font), then restart Zed. |
| Language problems (red imports, checker noise) | See your language module, e.g. [Python troubleshooting](languages/python/README.md#troubleshooting). |

## Contributing

Issues and pull requests are welcome, especially new [language modules](languages/README.md).
Every pull request runs an automatic check (`python .github/check.py` runs it locally): JSON
validity, language markers, script syntax, and no real user paths.
The core config reflects the maintainer's taste (JetBrains look, no AI); changes to it are
considered case by case, so for personal preferences, fork it.

## License

[MIT](LICENSE)
