# Zsh for Zed

Zsh support for the [Zed](https://zed.dev) editor.

Zed reads zsh files as Bash, so zsh-only syntax such as `${(%):-%n}` or `${signals[(i)INT]}`
breaks the colors after it. This extension uses a parser made for zsh instead.

It provides syntax highlighting, bracket matching, indentation and text objects. It doesn't
include a language server, so there is no completion or linting.

## Files

It opens these as Zsh:

- `.zshrc`, `.zshenv`, `.zprofile`, `.zlogin`, `.zlogout`, `.zsh_aliases`, `.zsh_profile`
- `*.zsh` and `*.zsh-theme`
- scripts whose first line runs `zsh`, such as `#!/usr/bin/env zsh`

For any other file, choose Zsh in Zed's language selector, or add it to Zed's settings:

```json
"file_types": {
  "Zsh": ["my-zsh-file"]
}
```

## Development

Run `zed: install dev extension` in Zed and choose this folder. Zed downloads the parser into
`grammars/` and compiles it.

If that fails with `couldn't find remote ref`, check `git config --global init.defaultObjectFormat`.
It must be `sha1` or unset, because Zed creates the folder with `git init`.

## Credits

- Parser: [tree-sitter-zsh](https://github.com/georgeharker/tree-sitter-zsh) by George Harker (MIT).
- The files in `languages/zsh/` are adapted from [Zed](https://github.com/zed-industries/zed)'s
  Bash support (GPL-3.0-or-later).

## License

[GPL-3.0-or-later](LICENSE)
