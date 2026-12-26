# tree-sitter-zevqir

Tree-sitter grammar for the [Zevqir](https://github.com/Akmalradityaw/Zevqir) programming language (`.zvk`).

This grammar targets syntax highlighting, bracket matching, indentation, outline symbols (`fn`, `struct`), and runnable detection in editors such as Zed. It intentionally stays lightweight and does not duplicate Zevqir's C11 type checker or semantic rules.

## Supported Syntax

- Comments: line (`//`) and block (`/* ... */`)
- Keywords: `let`, `const`, `fn`, `return`, `if`, `else`, `switch`, `case`, `default`, `for`, `while`, `do`, `break`, `continue`, `try`, `catch`, `finally`, `throw`, `struct`, `import`, `as`
- Built-in types: `int`, `float`, `double`, `bool`, `char`, `string`, `void`, `array`, `map`, `any`
- Literals: integers, floats, strings with escapes (`\n`, `\r`, `\t`, `\\`, `\"`, `\'`, `\0`), chars, `true`, `false`, `null`
- Constructs: function declarations (`fn_decl`), struct declarations (`struct_decl`), function calls (`call_expr`), member access (`member_expr`), operators, and delimiters

## Repository Layout

```text
grammar.js              Source Tree-sitter grammar
package.json            Package and Tree-sitter metadata
queries/highlights.scm  Default highlight queries
src/                    Generated parser (parser.c, grammar.json, node-types.json)
test/corpus/basics.txt  Corpus sample tests
```

## Development

Prerequisites: Node.js (`npm`/`npx`) and a C11 compiler (for `tree-sitter test`).

```bash
# Regenerate parser files after editing grammar.js
npx tree-sitter-cli generate

# Run corpus tests (requires a C compiler such as gcc/clang or MSVC)
npx tree-sitter-cli test

# Parse a .zvk file
npx tree-sitter-cli parse path/to/file.zvk
```

## Usage in Zed

Add this grammar to your Zed extension's `extension.toml`:

```toml
[grammars.zevqir]
repository = "https://github.com/Akmalradityaw/tree-sitter-zevqir"
rev = "<commit-sha>"
```

## Scope & Limitations

- `char` literals are scanned as a single atomic token (no separate `'` delimiter node).
- String interpolation and full AST-level expression precedence are out of scope for this highlighting grammar.

## License

MIT License. See [LICENSE](LICENSE).
