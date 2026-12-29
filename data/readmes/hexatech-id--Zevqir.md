<p align="center">
  <img src="assets/zevqir-icon.svg" alt="Zevqir Logo" width="110" />
</p>

<h1 align="center">Zevqir (<code>.zvk</code>)</h1>

<p align="center">
  Bahasa pemrograman bertipe jelas yang dibangun dari nol dengan C11 murni untuk terminal, skrip otomasi, hingga server HTTP non-blocking dalam satu binary kecil.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v3.0.0-blue" alt="Version v3.0.0" />
  <img src="https://img.shields.io/badge/standard-C11%20(-Werror%20-pedantic)-informational" alt="C11 Strict" />
  <img src="https://img.shields.io/badge/platforms-Linux%20%7C%20WSL2%20%7C%20Windows-lightgrey" alt="Platforms" />
  <img src="https://img.shields.io/badge/core-zero--dependency-success" alt="Zero-Dep Core" />
  <img src="https://img.shields.io/badge/memory-ASan%20%2B%20Valgrind%200%20leak-brightgreen" alt="Memory Safe" />
</p>

---

## Alasan Zevqir Dibuat

Zevqir dibangun dari nol menggunakan C11 tanpa runtime pihak ketiga untuk dua tujuan konkret:

1. Menguasai seluruh mekanisme internal bahasa pemrograman secara nyata: lexer dengan pelacakan `line:col`, parser recursive-descent, evaluator dengan lexical closure, compiler bytecode dan file biner `.zbc`, event loop jaringan non-blocking, package manager lokal, hingga language server JSON-RPC (`LSP v2`).
2. Menyediakan bahasa bertipe eksplisit bergaya C/Java yang bisa langsung dipakai dari terminal/REPL hingga REST API HTTP/1.1 dalam satu executable statis tanpa menginstal JVM, Node.js, atau interpreter eksternal.

## Keunggulan Utama

- **Zero-Dependency Core C11:** runtime default hanya bergantung pada `libc`, `libm`, dan socket OS (`POSIX` di Linux, `Winsock2` di Windows). Dukungan SQLite bersifat opsional (`WITH_SQLITE=1`).
- **Dual Execution Engine (Parity `20/20`):** kode `.zvk` dapat dijalankan via tree-walk evaluator atau dikompilasi ke bytecode stack-based `.zbc` (header 28 byte `"ZVBC"`, CRC32, dan tabel baris RLE) dengan hasil identik di 20 skenario parity.
- **HTTP/1.1 Non-Blocking Lintas OS:** event loop `epoll` di Linux dan `WSAPoll` di Windows, middleware `before`/`after` langsung di kode `.zvk`, CORS helper, parsing header/cookie, idle timeout 5 detik, dan batas koneksi simultan (`503`).
- **Tooling Lengkap dalam Satu Binary:** REPL multi-baris, linter statis (`--json`, `--deny-warnings`), test runner (`test_*`), formatter, generator dokumentasi (`///`), package manager lokal (`zevqir.toml`/`zevqir.lock`), serta LSP v2 (`zevqir lsp`).
- **Teruji Sanitasi Memori:** lolos `clang -std=c11 -Wall -Wextra -Werror -pedantic`, ASan/UBSan pada seluruh suite, serta Valgrind `0 leak` pada jalur CLI, eksekusi program, dan LSP.

| Aspek | Zevqir `v3.0.0` | Catatan Faktual |
| :--- | :--- | :--- |
| Ukuran source runtime | 55 file `.c`, 31 header `.h` (9.858 LOC) | Tanpa library pihak ketiga pada build default |
| Binary Windows `-static` | ~432 KiB (`zevqir.exe`) | Standalone, tanpa DLL MinGW tambahan |
| Engine eksekusi | Tree-Walk + Bytecode VM `.zbc` | Parity `20/20`, termasuk mutable closure & `try...finally` |
| Event loop HTTP | `epoll` (Linux) / `WSAPoll` (Windows) | Plaintext HTTP/1.1; TLS/HTTPS dijadwalkan `v4.6.0` |
| Tooling bawaan | `repl`, `check`, `test`, `fmt`, `compile`, `doc`, `init`, `add`, `install`, `pkg list`, `lsp` | Semua tersedia langsung dari satu binary |
| Keamanan memori | ASan/UBSan + Valgrind `0 leak` | Diuji di Linux WSL2 Debian 13 |

## Arsitektur Singkat

```mermaid
flowchart LR
  SRC["File .zvk / REPL"] --> LEX["Lexer (src/lexer.c)"]
  LEX --> PAR["Parser & AST (src/parser*.c)"]
  PAR --> LINT["Linter & Docgen (lint.c / docgen.c)"]
  PAR --> EVAL["Tree-Walk Evaluator (eval*.c)"]
  PAR --> COMP["Bytecode Compiler (bc_compiler*.c)"]
  COMP --> ZBC["File .zbc (28B Header + CRC32)"]
  ZBC --> VM["Stack VM (src/vm.c)"]
  EVAL --> RT["Runtime: Stdlib / HTTP epoll & WSAPoll / Pkg"]
  VM --> RT
  PAR --> LSP["LSP v2 JSON-RPC (src/lsp*.c)"]
```

Detail penuh diagram state machine HTTP, alur `.zbc` dan upvalue closure, serta peta modul tersedia di [ARCHITECTURE.md](ARCHITECTURE.md).

## Instalasi

### Windows (Installer GUI)

1. Unduh `zevqir-3.0.0-setup.exe` dan `SHA256SUMS.txt` dari halaman [GitHub Releases](https://github.com/Akmalradityaw/Zevqir/releases).
2. Verifikasi checksum di PowerShell (opsional tetapi disarankan karena installer belum memakai code signing):
   ```powershell
   Get-FileHash .\zevqir-3.0.0-setup.exe -Algorithm SHA256
   ```
3. Jalankan installer `.exe` (jika muncul peringatan Windows SmartScreen untuk publisher tak dikenal, pilih `More info` -> `Run anyway` hanya setelah checksum cocok).
4. Installer menambahkan folder instalasi ke `PATH`, memasang ikon `.zvk`, dan menambahkan menu klik kanan `Run with Zevqir` (`cmd.exe /k`) tanpa membajak klik ganda dari editor.
5. Buka terminal baru dan uji:
   ```powershell
   zevqir --version
   ```

### Linux / WSL2 (`x86_64`)

1. Unduh `zevqir-3.0.0-linux-x86_64.tar.gz` dan `SHA256SUMS.txt` dari GitHub Releases.
2. Verifikasi dan pasang:
   ```bash
   sha256sum -c SHA256SUMS.txt --ignore-missing
   tar -xzf zevqir-3.0.0-linux-x86_64.tar.gz
   cd zevqir-3.0.0-linux-x86_64
   ./install.sh
   zevqir --version
   ```
   Output yang diharapkan:
   ```text
   Zevqir v3.0.0
   ```

### Build dari Source

Prasyarat: `clang`, `make`, `python3`, `curl` (opsional: `valgrind` untuk uji leak, `libsqlite3-dev` untuk `WITH_SQLITE=1`, dan `x86_64-w64-mingw32-gcc` untuk cross-compile Windows).

```bash
cd ~/my-lang
make clean && make && make test
make e2e
make debug        # build dengan ASan + UBSan
make valgrind     # verifikasi 0 leak pada CLI, hello.zvk, dan test_cli
make WITH_SQLITE=1  # opsional: aktifkan built-in db_* SQLite
make windows      # cross-compile standalone build/zevqir.exe (-static -lws2_32 -lm)
```

## Contoh Penggunaan

### 1. CLI Dasar, Tipe Data, dan Mutable Closure

Simpan sebagai `counter.zvk` lalu jalankan dengan `./build/zevqir run counter.zvk`:

```text
fn make_counter(start: int) -> func {
  let n: int = start;
  return fn() -> int {
    n = n + 1;
    return n;
  };
}

let next_id = make_counter(10);
println("ID:", next_id(), next_id(), next_id());
```

Output:

```text
ID: 11 12 13
```

### 2. REST API HTTP/1.1 dengan Middleware & JSON

Contoh diambil dari pola `examples/api.zvk` ditambah middleware `before`:

```text
fn auth(req) -> map {
  if (!has(req["headers"], "x-api-key")) {
    return {"status": 401, "body": {"ok": false, "error": "unauthorized"}};
  }
  return {};
}

fn get_user(req) -> map {
  let uid: string = req["params"]["id"];
  let role: string = has(req["query"], "role") ? req["query"]["role"] : "member";
  return {"ok": true, "id": uid, "role": role};
}

http_use("before", "auth");
http_route("GET", "/users/:id", "get_user");
http_serve(18080);
```

Jalankan server dengan `./build/zevqir run examples/api.zvk` (atau tambahkan `--debug` untuk mengaktifkan endpoint `/_debug`).

### 3. Kompilasi Bytecode `.zbc` & Tooling Harian

```bash
./build/zevqir compile examples/hello.zvk -o build/hello.zbc
./build/zevqir run build/hello.zbc
./build/zevqir run examples/hello.zvk --vm
./build/zevqir check examples/hello.zvk --json
./build/zevqir test tests/sample_suite.zvk
./build/zevqir fmt examples/hello.zvk
./build/zevqir doc examples/api.zvk -o build/api_doc.md
./build/zevqir init my_app
./build/zevqir repl
```

## Referensi Cepat

### Subcommand & Flag CLI

| Perintah / Flag | Fungsi |
| :--- | :--- |
| `zevqir` / `zevqir repl` | Membuka mode REPL interaktif (`.help`, `.vars`, `.type`, `.clear`, `.exit`) |
| `zevqir run <file.zvk\|.zbc>` | Menjalankan file sumber atau bytecode `.zbc` |
| `zevqir compile <f> -o <o.zbc>` | Mengompilasi file `.zvk` ke format biner `.zbc` |
| `zevqir check <file.zvk>` | Validasi sintaks dan lint statis tanpa eksekusi |
| `zevqir test <file.zvk>` | Menjalankan seluruh fungsi `test_*` |
| `zevqir fmt <file.zvk\|->` | Memformat source file atau `stdin` ke `stdout` |
| `zevqir doc <f> [-o <md>]` | Menghasilkan dokumentasi Markdown dari komentar `///` |
| `zevqir init [name]` | Membuat proyek lokal (`zevqir.toml` dan `src/main.zvk`) |
| `zevqir add <n> --path <dir>` | Menambahkan dependensi path lokal ke `zevqir.toml` |
| `zevqir install` | Menyinkronkan dependensi lokal ke `zevqir.lock` |
| `zevqir pkg list` | Menampilkan daftar dependensi dari `zevqir.toml` |
| `zevqir lsp` | Menjalankan server JSON-RPC LSP v2 melalui `stdio` |
| `--dump-tokens <f>` / `--dump-ast <f>` | Mencetak daftar token atau struktur AST |
| `--vm` / `--debug` / `--max-steps <N>` | Jalankan via VM, aktifkan `/_debug`, atau batasi langkah eksekusi |
| `--json` / `--deny-warnings` | Output diagnostik JSON atau gagal saat ada warning lint |
| `--version`, `-v` / `--help`, `-h` | Mencetak versi atau bantuan CLI |

Panduan lengkap setiap perintah dan exit code ada di [docs/CLI_REFERENCE.md](docs/CLI_REFERENCE.md).

### Platform & Artefak Rilis

| Platform | Artefak / Jalur Build | Backend HTTP | Status |
| :--- | :--- | :--- | :--- |
| Linux / WSL2 (`x86_64`) | `zevqir-3.0.0-linux-x86_64.tar.gz` + `install.sh` | `epoll` non-blocking | Teruji |
| Windows Native (`x86_64`) | `zevqir-3.0.0-setup.exe` (`-static`) | `WSAPoll` non-blocking | Teruji |
| Zed Editor | `extensions/zevqir-zed/` + repo grammar | WASM LSP adapter (scaffold) | Lihat [docs/EXTENSION_NEXT_PLAN.md](docs/EXTENSION_NEXT_PLAN.md) |
| VS Code | `extensions/zevqir-vscode/` | Syntax + snippet + icon | Siap paket `.vsix` |

### Status Verifikasi `v3.0.0`

| Pengujian | Cakupan | Hasil |
| :--- | :--- | :--- |
| Linux Release (`make test`) | `test_smoke` (`Zevqir v3.0.0`), `test_cli` (`14/14`) | `[OK]` |
| Linux ASan/UBSan (`make debug`) | `test_e2e.sh` (`12/12`), `test_http_mw.sh`, `test_http_concurrent.sh` (`20/20`), `test_vm_parity.sh` (`20/20` + arity + corrupt `.zbc`), `test_stdlib_v24.zvk` (`4/4`), `test_lint.sh`, `test_pkg.sh`, `test_v29.sh`, `test_lsp.py` v2 | `[OK]` |
| Valgrind | `--version`, `examples/hello.zvk`, `lsp v2` | `[OK]` 0 leak, 0 error |
| Windows MinGW-w64 (`-static`) | Compile 0 warning, `--version`, `hello.zvk`, `sample_suite.zvk`, `try...finally` `.zbc`, HTTP Winsock2 `200` | `[OK]` |
| Belum diuji di env ini | Build Rust WASM `extensions/zevqir-zed`, build `WITH_SQLITE=1`, refactor 8 file `> 300 LOC` | Ditunda |

## Ekosistem Editor

- Grammar Tree-sitter publik: [Akmalradityaw/tree-sitter-zevqir](https://github.com/Akmalradityaw/tree-sitter-zevqir) (`rev: bd402702a64868eeb31fec002f69b32c037f71ca`).
- Ekstensi Zed: `extensions/zevqir-zed/` (highlight, brackets, indents, outline, runnables, keymap `F5`/`Shift+F5`, scaffold WASM LSP).
- Ekstensi VS Code: `extensions/zevqir-vscode/` (TextMate grammar, snippets, ikon `.zvk`).
- Status dan langkah publikasi: [docs/EXTENSION_NEXT_PLAN.md](docs/EXTENSION_NEXT_PLAN.md).

## Peta Dokumentasi

| Dokumen | Isi Utama |
| :--- | :--- |
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | Panduan langkah demi langkah dari instalasi sampai API HTTP & `.zbc` |
| [docs/CLI_REFERENCE.md](docs/CLI_REFERENCE.md) | Referensi penuh subcommand, flag, contoh output, dan exit code |
| [docs/LANGUAGE_SPEC.md](docs/LANGUAGE_SPEC.md) | Grammar EBNF, tipe, closure, `.zbc`, `pkg:`, dan tabel 58 built-in |
| [docs/SECURITY.md](docs/SECURITY.md) | Batas resource defensif, validasi HTTP/`.zbc`/`pkg`, dan verifikasi rilis |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Diagram arsitektur Mermaid, state machine HTTP, `.zbc`, LSP v2, peta modul |
| [PRD.md](PRD.md) | Visi produk, persona, scope `v1.0`-`v5.0`, Non-Goals, dan metrik |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Prasyarat kontributor, aturan C11 `<= 300 LOC`, GitFlow, dan matriks test |
| [ROADMAP.md](ROADMAP.md) | Spesifikasi rinci dari `v0.1.0` sampai `v5.0.0` (termasuk rencana `ZFrame`) |
| [CHANGELOG.md](CHANGELOG.md) | Riwayat perubahan per versi |
| [docs/EXTENSION_NEXT_PLAN.md](docs/EXTENSION_NEXT_PLAN.md) | Status ekstensi Zed/VS Code dan backlog `v4.x` |
