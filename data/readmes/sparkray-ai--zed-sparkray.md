# SparkRay MCP Server for Zed

Official [Zed](https://zed.dev) context server extension for [SparkRay](https://sparkray.ai) — discover 700+ image, video, audio, and language models, inspect exact USD quotes before spending, and run tasks directly from the Zed Agent Panel.

- [SparkRay Website](https://sparkray.ai) · [Documentation](https://sparkray.ai/docs) · [MCP Guide](https://sparkray.ai/developers/mcp) · [`@sparkray/mcp` on npm](https://www.npmjs.com/package/@sparkray/mcp)

## How It Works

This extension installs and launches the official [`@sparkray/mcp`](https://github.com/sparkray-ai/sparkray-mcp) stdio server using Zed's managed Node runtime (equivalent to running `npx -y @sparkray/mcp`) and passes `SPARKRAY_API_KEY` from your Zed settings.

## Configuration

1. Install **SparkRay MCP Server** from Zed Extensions (`zed: extensions`).
2. Create an API key at [sparkray.ai/console/keys](https://sparkray.ai/console/keys).
3. Configure your Zed `settings.json`:

```json
{
  "context_servers": {
    "sparkray": {
      "settings": {
        "sparkray_api_key": "sk-sr-..."
      }
    }
  }
}
```

### Optional Hosted Remote MCP

Prefer zero local npm installs? SparkRay also offers Hosted Remote MCP at `https://mcp.sparkray.ai/mcp` with OAuth 2.1 and daily spend caps — see [sparkray.ai/developers/mcp](https://sparkray.ai/developers/mcp).

## Development

```bash
rustup target add wasm32-wasip1 wasm32-wasip2
cargo test
cargo clippy --all-targets -- -D warnings
cargo check --target wasm32-wasip1
cargo check --target wasm32-wasip2
```

## License

MIT — see [LICENSE](LICENSE).
