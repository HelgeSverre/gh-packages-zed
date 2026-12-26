# Zevqir (`.zvk`)

Bahasa pemrograman yang dibangun dari nol dengan **C11** (tanpa dependensi pihak ketiga selain `libc`, `libm`, dan POSIX socket Linux).

## Build & Uji

```bash
cd ~/my-lang
make clean && make && make test
make e2e
make valgrind
```

## Penggunaan Cepat

```bash
# Menjalankan file .zvk di terminal
./build/zevqir run examples/hello.zvk
./build/zevqir run examples/calculator_cli.zvk

# Mode REPL interaktif (.help, .vars, .type, .clear, .exit)
./build/zevqir
./build/zevqir repl

# Tooling & inspeksi
./build/zevqir --dump-tokens examples/hello.zvk
./build/zevqir --dump-ast examples/hello.zvk
./build/zevqir check examples/hello.zvk
./build/zevqir test tests/sample_suite.zvk
./build/zevqir fmt examples/hello.zvk

# Bytecode VM (subset ekspresi & print/println)
./build/zevqir run examples/expr.zvk --vm

# Server HTTP dengan handler fungsi .zvk
./build/zevqir run examples/api.zvk
./build/zevqir run examples/api.zvk --debug
```

## Dokumentasi

- [ROADMAP.md](ROADMAP.md) — spesifikasi desain dan rencana versi `v0.1.0` sampai `v2.0.0`.
- [docs/LANGUAGE_SPEC.md](docs/LANGUAGE_SPEC.md) — grammar EBNF, tipe, built-in, dan exit code.
- [docs/SECURITY.md](docs/SECURITY.md) — batas resource dan catatan keamanan HTTP/parser.
- [CHANGELOG.md](CHANGELOG.md) — riwayat perubahan.
- Grammar Tree-sitter (Zed): [Akmalradityaw/tree-sitter-zevqir](https://github.com/Akmalradityaw/tree-sitter-zevqir)
