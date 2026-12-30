<h1 align="center">Sunset</h1>

<p align="center">
  A <a href="https://zed.dev">Zed</a> theme ported from <a href="https://helix-editor.com">Helix</a>'s <a href="https://github.com/helix-editor/helix/blob/a05c151bb6e8e9c65ec390b0ae2afe7a5efd619b/runtime/themes/sunset.toml">sunset.toml</a>.<br>
  Dark, warm-toned palette with a single variant, using Zed's <a href="https://zed.dev/schema/themes/v0.2.0.json">theme schema v0.2.0</a>.
</p>

<p align="center">
  <img src="assets/preview.png" alt="Sunset theme in Zed, showing Haskell source code and the Git panel" width="800">
</p>

## Installation

Zed loads custom themes from `~/.config/zed/themes` (`$XDG_CONFIG_HOME/zed/themes` if set). Pick one of the methods below.

```console
# using curl
foo@bar:~$ mkdir -p ~/.config/zed/themes
foo@bar:~$ curl -fsSL https://raw.githubusercontent.com/filipondios/sunset/refs/heads/main/sunset.json -o ~/.config/zed/themes/sunset.json
```

```console
# or using wget
foo@bar:~$ mkdir -p ~/.config/zed/themes
foo@bar:~$ wget -qO ~/.config/zed/themes/sunset.json https://raw.githubusercontent.com/filipondios/sunset/refs/heads/main/sunset.json
```

Alternatively, you can clone the repo and run the `install.sh` script with `--install-copy` (so it copies the theme file to `~/.config/zed/themes`) or `--install-link` (to create a symlink, so pulling updates in the cloned repo updates the theme):

```console
foo@bar:~$ git clone https://github.com/filipondios/sunset.git && cd sunset
foo@bar:~$ ./install.sh --install-copy
# or: ./install.sh --install-link
```

### Activate the theme

Open the Command Palette in Zed and run **Select Theme** -> **Sunset**, or add this lines to the file `~/.config/zed/settings.json`:

```json
{
  "theme": "Sunset"
}
```

To update later, re-run the curl/wget command, `git pull` if you installed via `--install-link`, or `./install.sh --install-copy` after pulling.

## Credits

Based on Egor Afanasin's [sunset.toml](https://github.com/helix-editor/helix/blob/a05c151bb6e8e9c65ec390b0ae2afe7a5efd619b/runtime/themes/sunset.toml) theme for Helix, adapted for Zed by [filipondios](https://github.com/filipondios).

## License

[MIT](LICENSE)
