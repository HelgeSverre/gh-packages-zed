# Bazel Extension for Zed (`zed-bazel`)

A **Rust/WASM (`wasm32-wasip2`)** [Zed](https://zed.dev) extension providing first-class **Bazel & Starlark** support:

- **Automatic `starpls` LSP:** Uses `starpls` on `PATH` (or your custom `lsp.starpls.binary` settings), otherwise automatically downloads and caches the latest prebuilt release from [`withered-magic/starpls`](https://github.com/withered-magic/starpls) (macOS ARM64/x86_64, Linux ARM64/x86_64, Windows x86_64) with `--experimental_enable_label_completions`, `--experimental_infer_ctx_attributes`, and auto-detected `--bazel_path` (`bazelisk` or `bazel`).
- **Bazel / Starlark Tree-sitter Grammar:** Syntax highlighting, bracket matching, and indentation for `BUILD`, `BUILD.bazel`, `MODULE.bazel`, `WORKSPACE*`, `REPO.bazel`, `*.bzl`, `*.bazel`, `*.star`, and `*.sky`.
- **Target Symbol Outline (`Cmd+Shift+O` / `Ctrl+Shift+O`):** Lists Starlark `def` functions and named Bazel targets (`cc_binary`, `go_library`, `proto_library`, etc.).
- **Clickable Gutter Play Buttons (`▶`) on Every Target:**
  - `*_test` rules → `bazel test`, `bazel test --test_output=all`, `bazel build`
  - `*_binary` rules → `bazel run`, `bazel build`
  - Other targets (`*_library`, `proto_library`, etc.) → `bazel build`, `bazel query --output=build`

---

## Install in Zed (Dev Extension)

1. Clone this repository:
   ```bash
   git clone https://github.com/rskulles/zed-bazel.git
   ```
2. Open Zed and run **`zed: install dev extension`** from the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`).
3. Select the cloned `zed-bazel` directory.
4. Open any `BUILD.bazel`, `MODULE.bazel`, or `*.bzl` file — `starpls` will auto-download on first open and gutter `▶` buttons will appear next to every target.

> **Prerequisite for building a dev extension:** Rust with the `wasm32-wasip2` target (`rustup target add wasm32-wasip2`).

---

## Optional Configuration

### `buildifier` Formatting on Save
Install [`buildifier`](https://github.com/bazelbuild/buildtools) (e.g. `brew install buildifier`) and add to your Zed `settings.json`:
```json
{
  "languages": {
    "Bazel": {
      "formatter": {
        "external": {
          "command": "buildifier",
          "arguments": ["-mode=fix", "-type=auto", "-path={buffer_path}"]
        }
      }
    }
  }
}
```

### Custom `starpls` Binary or Arguments
```json
{
  "lsp": {
    "starpls": {
      "binary": {
        "path": "/path/to/starpls",
        "arguments": ["server", "--experimental_enable_label_completions"]
      }
    }
  }
}
```

### Project-Specific Gutter Tasks (`.zed/tasks.json`)
You can attach extra repo-specific Bazel flags (such as ASan, Go race detector, or cross-compilation configs) to the same gutter play buttons via `.zed/tasks.json`:
```json
[
  {
    "label": "bazel test --config=asan :$ZED_CUSTOM_bazel_target",
    "command": "bazel",
    "args": ["test", "--config=asan", ":$ZED_CUSTOM_bazel_target"],
    "cwd": "$ZED_DIRNAME",
    "tags": ["bazel-test"]
  },
  {
    "label": "bazel test --race :$ZED_CUSTOM_bazel_target",
    "command": "bazel",
    "args": ["test", "--@rules_go//go/config:race", ":$ZED_CUSTOM_bazel_target"],
    "cwd": "$ZED_DIRNAME",
    "tags": ["bazel-test"]
  }
]
```

## License
MIT — see [LICENSE](LICENSE).
