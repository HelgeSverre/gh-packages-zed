## Zed: BZW Highlighter

A Zed extension that provides a language highlighter for BZFlag map files (`.bzw`).

Right now, it provides highlighting and adds `+` and `-` as word characters. I don't think anything else is necessary (since bzfs doesn't care about whitespace, indentations aren't necessary; there are no brackets to match; nothing needs redacting), but I'm open to suggestions!

The tree-sitter grammar used for this extension can be found in [this repository](https://github.com/TheGiraffe3/tree-sitter-bzw-grammar).

Code in this repository is licensed under the MIT. Contributions welcome!
