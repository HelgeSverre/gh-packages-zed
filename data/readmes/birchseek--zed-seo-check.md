# BirchSeek SEO Check for Zed

Checks Markdown and MDX posts for SEO problems while you write. The problems are in the text and in
the diagnostics panel, and some have a quick fix. It needs no account, and your text stays on your
computer.

It finds titles and descriptions that Google cuts (measured in pixels), a missing description, a
missing or second h1, heading levels that are left out, images with no alt text, links to files that
do not exist, and figures with no source link. The
[rules](https://github.com/birchseek/integrations/tree/main/language-server#rules) are in the
language server, [`@birchseek/language-server`](https://www.npmjs.com/package/@birchseek/language-server).

## Install

The extension is not in Zed's extension list yet. Clone this repository, run "zed: install dev
extension" in Zed and choose the folder. Zed compiles it with Rust from [rustup](https://rustup.rs).
For MDX, install the MDX extension too.

The extension installs the language server from npm. When `birchseek-language-server` is in your
`PATH`, it uses that one.

## Which files it checks

By default it checks files in folders named `content`, `blog`, `posts`, `_posts`, `_drafts`,
`articles` and `news`. It leaves out README, CHANGELOG, CONTRIBUTING, LICENSE and similar files.

## Settings

In the `settings.json` of Zed or of a project:

```json
{
  "lsp": {
    "birchseek-seo": {
      "settings": {
        "include": ["**/src/pages/guides/**"],
        "titleSuffix": " | Acme",
        "rules": { "figure-source": "off" }
      }
    }
  }
}
```

[All settings](https://github.com/birchseek/integrations/tree/main/language-server#settings)

## Development

```sh
cargo clippy --target wasm32-wasip2 -- -D warnings
```

Report problems with a rule in [birchseek/integrations](https://github.com/birchseek/integrations/issues).

Made by [BirchSeek](https://birchseek.com). Questions: contact@birchseek.com. MIT license.
