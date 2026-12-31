# Zed RPC

Discord Rich Presence for [Zed](https://zed.dev), wherever your code runs:
**local**, **WSL**, **SSH** or **dev containers**.

- **Remote-ready** No `socat`, no `npiperelay`, nothing to install on the remote
  machine.
- **Always in sync** The focused window, its visible project and its active file.
- **Rich file icons** 585 icons for languages, tools and configs, from
  [Material Icon Theme][theme].
- **Private projects** List the ones that must never show up.
- **Idle detection** Shows that you are away, or hides the presence.
- **Customizable** Every line of text can be changed.

## Status

This is a prototype: there is no release yet, so you have to build it.

| Zed runs on | Project in                     | State      |
| ----------- | ------------------------------ | ---------- |
| Windows     | Local, SSH, WSL, dev container | Working    |
| macOS       | Any                            | Not tested |
| Linux       | Any                            | Not tested |

## Install

You need [Rust](https://rustup.rs), installed with `rustup`. Get the code:

```sh
git clone https://github.com/aefly/zed-rpc
cd zed-rpc
```

Then run the script for your system. On Windows, in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install.ps1
```

On macOS and Linux:

```sh
./scripts/install.sh
```

Zed loads the extension right away. Run the script again to update it. To remove
it, uninstall **Zed RPC** from the extensions page of Zed.

Your projects can be anywhere: nothing has to be installed in WSL, on the SSH
server or in the container.

## Settings

Everything works without any setting. To change something, open your user
settings (`zed: open settings file`) and add only what you need. These are all
the settings, with their default values:

```jsonc
{
    "context_servers": {
        "zed-rpc": {
            "settings": {
                // First line, when a file is open
                "details": "Editing {file}",
                // First line, when no file is open
                "no_file": "Browsing the project",
                // Second line
                "state": "{project} · {remote}",
                // Time since Zed was started
                "show_elapsed": true,

                // Seconds without activity before being idle, 0 to disable
                "idle_after": 300,
                // First line, when idle
                "idle_text": "Idle",
                // Hide the presence instead of showing it as idle
                "hide_when_idle": false,

                // Projects to keep secret, such as ["acme", "C:/clients"]
                "private_projects": [],
                // Only line shown for them
                "private_text": "Working on a private project",

                // Folder of your own icons, with the same file names
                "icons_url": "https://raw.githubusercontent.com/aefly/zed-rpc/main/assets/icons",
                // Path of db.sqlite, if Zed uses a custom data folder
                "database": null,
            },
        },
    },
}
```

To use your own Discord application, add its ID as `application_id`.

Do not use the `.zed/settings.json` of a project: a single process publishes for
all windows. If a setting is invalid, nothing is published, so that a typo
cannot reveal a private project.

### Placeholders

They can be used in `details`, `no_file`, `state` and `idle_text`:

| Placeholder  | Example                                          |
| ------------ | ------------------------------------------------ |
| `{file}`     | `main.rs`                                        |
| `{path}`     | `src/main.rs`                                    |
| `{project}`  | `my-project`                                     |
| `{language}` | `Rust`                                           |
| `{remote}`   | `WSL`, `SSH`, `Dev Container`, or empty if local |

### Private projects

`private_projects` accepts, ignoring case:

- a folder name: `"acme"` covers everything under any folder named `acme`;
- a path: `"C:/clients"` or `"/home/me/work"` covers what it contains.

Discord then only gets `private_text` (or `idle_text`) and the elapsed time: no
file, project, language or connection type.

## Nothing shows up?

1. In the Discord settings, check that sharing your activity is enabled.
2. In Zed, check that `disable_ai` is not set. It prevents the extension from
   starting, for the reason given below.
3. Ask the helper what it sees. This publishes nothing. In PowerShell:

    ```powershell
    cd $env:LOCALAPPDATA\Zed\extensions\work\zed-rpc\dev
    .\zed-rpc-helper.exe status
    ```

## How it works

A Discord extension usually relies on a language server. Zed runs those where
the code is, so with a remote project they cannot reach Discord.

Zed runs MCP servers on your own machine instead. This extension provides one,
with no tool for the AI, only to start a small helper next to Discord:

```mermaid
flowchart LR
    subgraph remote["WSL, SSH or dev container"]
        code["Your code"]
    end
    subgraph local["Your machine"]
        zed["Zed"] -->|writes| database[("Local database")]
        database -->|read-only| helper["zed-rpc helper"]
        helper -->|IPC| discord["Discord"]
    end
    code <--> zed
```

The helper opens Zed's local database read-only, and only talks to the Discord
app. Discord itself downloads the icons from this repository.

### Limits

- The database is internal to Zed: an update of Zed can break the extension.
- Zed plans to replace extensions like this one with a
  [registry of MCP servers][registry], and does not accept new ones in its store
  for now.

## Development

```sh
cd helper && cargo test
```

- `src` is the extension, which only starts the helper.
- `helper` is the program that reads Zed and talks to Discord.
- `scripts/build-icons.sh` builds the icons and their mapping again. It
  overwrites every icon except `zed.png`.

## Credits

The icons come from [Material Icon Theme][theme], under the MIT license. See
[assets/NOTICE.md](assets/NOTICE.md).

## License

This project is licensed under the [MIT](./LICENSE) license.

[registry]: https://github.com/zed-industries/zed/issues/59351
[theme]: https://github.com/material-extensions/vscode-material-icon-theme
