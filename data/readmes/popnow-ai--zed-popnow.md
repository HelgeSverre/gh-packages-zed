# PopNow MCP for Zed

Official [Zed](https://zed.dev/) context server extension for [PopNow](https://popnow.ai), wrapping the [`@popnow/mcp`](https://www.npmjs.com/package/@popnow/mcp) stdio bridge (`https://api.popnow.ai/api/v1/mcp`).

## Features

- Exposes PopNow's AI image, video, music, and speech generation tools inside Zed's agent panel.
- Automatically installs and updates `@popnow/mcp` via Zed's npm extension API and launches it with Zed's managed Node.js binary.
- Reads `popnow_api_key` solely from Zed's `ContextServerSettings` and passes it only to the spawned child process via `POPNOW_API_KEY`.
- Direct USD pay-as-you-go metering from your PopNow API balance; failed tasks are refunded automatically.

## Configuration

1. Create an API key (with an optional spend cap) at <https://popnow.ai/api/console/keys>.
2. Add the key to your Zed `settings.json`:

```json
{
  "context_servers": {
    "popnow": {
      "settings": {
        "popnow_api_key": "sk-popnow-..."
      }
    }
  }
}
```

Optionally set `"popnow_mcp_url"` to override the default MCP endpoint (`https://api.popnow.ai/api/v1/mcp`).

## Building

```bash
rustup target add wasm32-wasip2
cargo build --release --locked --target wasm32-wasip2
cargo test --locked
```

## Security

See [SECURITY.md](./SECURITY.md) for vulnerability reporting and credential handling details.

## License

MIT — Copyright (c) 2026 PopNow AI, LLC.
