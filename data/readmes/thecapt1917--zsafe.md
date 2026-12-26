<p align="center">
  <img src="docs/assets/banner.svg" alt="zsafe banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Zig-0.17.1-F7A41D?style=flat-square&logo=zig&logoColor=white" alt="Zig 0.17.1" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License MIT" />
  <img src="https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/rules-ZSAFE001--ZSAFE006-orange?style=flat-square" alt="Analyzer Rules ZSAFE001-ZSAFE006" />
</p>

Memory-safety helpers, static analyzer, and minimal LSP for Zig `0.17.1`.

zsafe does **not** replace Zig's manual control and is **not** equivalent to Rust's borrow checker. See [docs/safety-model.md](docs/safety-model.md) for exact guarantees, unsafe boundaries, and limits.

## Requirements

- Zig `0.17.1`
- Zero external dependencies

## Installation

```bash
zig fetch --save git+https://github.com/thecapt1917/zsafe.git
```

In `build.zig`:

```zig
const zsafe_dep = b.dependency("zsafe", .{ .target = target, .optimize = optimize });
exe.root_module.addImport("zsafe", zsafe_dep.module("zsafe"));
```

## Quick Commands

```bash
zig build test --summary all            # Library, analyzer, and LSP tests
zig build examples                      # Run all examples
zig build bench -Doptimize=ReleaseFast  # Run micro-benchmark
zig build                               # Build zsafe-analyzer & zsafe-lsp
```

## Tooling

```bash
zig-out/bin/zsafe-analyzer src --format=text
zig-out/bin/zsafe-lsp                   # JSON-RPC 2.0 over stdio
```

## API Overview

| Module | Types |
|--------|-------|
| `src/core/` | `Error`, `Owned(T)`, `Borrowed(T)`, `BorrowedMut(T)`, `Scope`, `ScopedRef(T)` |
| `src/containers/` | `SafeArray(T)`, `SafeString`, `SafeBuffer`, `SafeList(T)`, `SafeMap(K, V)`, `Pool(T)` |
| `src/resource/` | `Resource(T, CleanupErr)` |
| `src/sync/` | `Arc(T)` / `Shared(T)`, `Mutex(T)`, `RwLock(T)`, `IoMutex(T)`, `Channel(T)` |

## Documentation

- [Safety Model](docs/safety-model.md)
- [Ownership](docs/ownership.md)
- [Borrowing](docs/borrowing.md)
- [Lifetime & Scope](docs/lifetime.md)
- [Static Analyzer & LSP](docs/analyzer.md)
- [AI Agent Skill (`SKILL.md`)](SKILL.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
