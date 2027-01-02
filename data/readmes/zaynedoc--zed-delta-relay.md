# Zed-Delta Relay

An experimental bridge for continuing a private Codex conversation between Zed and Delta.

Build with `cargo build`; run checks with `python3 -m unittest -v`.

Start with [one Relay Codex agent in Zed](docs/unified.md). Private sync is opt-in.

Run the transparent ACP proxy: `target/debug/zed-delta-relay acp -- <agent> [args...]`.
Optional local recording and explicit Delta upload: [recording guide](docs/recording.md).
Read back a synced thread with `target/debug/zed-delta-relay review .relay`
([return-path checks](docs/return-path.md)). This does not resume a model session.

For restartable mock threads, see [persistent synthetic sessions](docs/synthetic-sessions.md).
For real adapter checks, see [Codex preflight and handoff](docs/codex-probe.md).
