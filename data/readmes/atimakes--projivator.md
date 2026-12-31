![Projivator development workspace manager banner](assets/branding/github-banner.png)

# Projivator

**Development preview · pre-alpha · `0.1.0-dev`**

Projivator helps Linux developers find local projects and open them in Zed
from a numbered terminal menu. If you switch between several repositories
during the day, you can pick a directory without typing its path.

The **Bash launcher** remains the primary entry point. The **native Rust
implementation** is available for evaluation after internal compatibility
acceptance. This snapshot runs from a checkout. Standalone installation,
configurable workspaces and general editor selection are still planned.

## What works today

Both implementations list immediate, non-hidden project directories in
three fixed categories, skip symbolic links below the home directory in
these paths and offer responsive terminal branding. A project can be a
directory without Git metadata.

```text
$HOME/DevStudio/Projects/OpenSource/
$HOME/DevStudio/Projects/Private/
$HOME/DevStudio/Playground/
```

For example, a directory named `atlas` directly inside `Playground` can
appear in the menu. Its nested directories are not listed separately.

## Quick start with Bash

Run these commands from the root of a trusted checkout on Linux.

```bash
./bin/projivator --help
./bin/projivator --version
./bin/projivator
```

Choose a project number to request a new Zed window. Enter `0` to exit.
Bash looks up `zed` on `PATH`. Use trusted directories and executables.
Bash checks paths and opens them in separate steps, so concurrent
replacements can race validation.

## Evaluate the native Rust implementation

Use Linux x86_64, Rust and Cargo with edition 2024 support, and the
standard Cargo target directory. Build and run from the same checkout.

```bash
cargo build --offline --locked --release
./target/release/projivator --help
./target/release/projivator --version
./target/release/projivator
```

Keep the executable in place. It resolves `VERSION` from the repository
layout under `target/debug` or `target/release`. Copying the binary alone
to another directory breaks that lookup.

Native discovery uses Linux filesystem descriptors and rejects mount
transitions. The current policy requires an ext4 root mount and Linux
`openat2` support. A separately mounted home can prevent discovery.
Native launch accepts only the validated user-local Zed installation
or its supported alias on `PATH`. Ownership, permissions and executable
format checks cannot establish the editor's authenticity. See the
[editor contract](docs/EDITOR-VALIDATION.md) before trying a launch.

## Requirements and usage

| Task | Requirements |
| --- | --- |
| Run the launcher | Linux, Bash 4.0 or later for the `${locale,,}` syntax, GNU utilities including `readlink` and an absolute `HOME` |
| Open a project | Trusted Zed installation meeting the chosen implementation's rules |
| Build the native preview | Linux x86_64, Rust/Cargo as above and a working system linker |
| Run isolated verification | Linux x86_64, Bubblewrap and the [verification prerequisites](docs/VERIFICATION.md) |

Bash 4.0 is a syntax requirement only. The minimum supported Bash
version has yet to be verified.

Use `--help` for usage or `--version` for the full version. Set
`NO_COLOR=1` to disable color. The header adapts to terminal width and
uses a plain form for redirected output. No alias or system command
is installed. Other operating systems are unsupported in this preview.

The Bash launcher checks terminal width with `stty size` and falls back
to `COLUMNS`. At 90 columns or more it can show the full banner with a
UTF-8 locale and valid banner asset. A compact header fits from 45
columns. Narrow or unknown widths use the name alone. Menu entries
can still wrap.

## Verification

Review the [verification guide](docs/VERIFICATION.md) first. Run one
command at a time from the repository root.

```bash
bash tests/verify.sh --help
bash tests/verify.sh
bash tests/verify.sh --full
bash tests/verify.sh --benchmark
```

The default profile runs isolated regression checks. Full adds terminal,
editor and differential compatibility checks. Only the explicit benchmark
profile takes performance measurements.

## Historical performance

On 2026-12-29, one Linux reference system received the complete selection
prompt for 250 synthetic projects in a median of **4.23 ms** with native
Rust and **33.61 ms** with Bash. This measured time to the prompt, before
any selection or editor launch. See [Benchmarks](docs/BENCHMARKS.md) for
the measured inputs, sample sizes and limits.

## Architecture and roadmap

The Rust implementation separates discovery, presentation and editor
launch. The Bash launcher supplies the historical behavior for
[compatibility checks](docs/NATIVE-COMPATIBILITY.md). See the
[architecture overview](docs/ARCHITECTURE.md) for the execution flow.

The next product goal is a standalone workspace manager with setup,
search and configurable editors. The [roadmap](ROADMAP.md) covers later
Zed integration, other IDEs and graphical interface exploration.

## Contributing and security

See [Contributing](CONTRIBUTING.md) for review and testing guidance.
Keep sensitive findings out of public issues. The [security policy](SECURITY.md)
explains how to report vulnerabilities privately.

## Development history

Follow the transition from a private launcher to native Rust in the
[development history](docs/DEVELOPMENT-HISTORY.md). The
[changelog](CHANGELOG.md) summarizes implemented changes.

## Author, Developer & Maintainer

**Atilla Uygur-Bicil (AtiMakes) — Author, Developer & Maintainer.**

### Human-led, AI-assisted development

Atilla Uygur-Bicil (AtiMakes) conceived, directed and developed Projivator
with substantial AI-assisted collaboration. ChatGPT and Codex supported
architecture discussions, implementation, testing, documentation,
problem-solving and technical reviews.

The maintainer actively participated in development, defined requirements,
evaluated proposals, made architectural and technical decisions, reviewed
results and determined acceptance criteria. The maintainer retains
responsibility for the project, implementation, security, acceptance and
publication. AI-assisted contributions are subject to review for
correctness, security and applicable third-party rights.

## Software license and graphical branding

The [MIT License](LICENSE) covers eligible materials, including earlier
eligible Git revisions, source code, tests, fixtures, public documentation,
examples, configuration, manifests, the color palette and terminal banner.
It covers eligible launcher material incorporated into Projivator. The
separate original Atillium Dev Launcher repository retains its own terms.
Independent third-party rights remain in effect.

The seven logo, banner, social preview and icon files listed in
[BRANDING.md](BRANDING.md) have separate permissions. Ordinary forks may
retain the files. Using the artwork to identify a modified product may
require separate permission. See the [asset guide](assets/README.md) for
typography and licensing details.
