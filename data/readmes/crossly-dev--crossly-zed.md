# Crossly for Zed

A [Zed](https://zed.dev) extension that adds the **Crossly MCP server** to Zed's Agent Panel, so the agent can run a reselling account on [Crossly](https://crossly.net): crosspost an item to eBay, Poshmark, Mercari, Depop, Grailed, Etsy and more, keep one inventory in sync, handle orders, tracking, offers and buyer messages.

The extension installs and runs the [`@crossly/mcp`](https://www.npmjs.com/package/@crossly/mcp) npm package with Zed's bundled Node.js. Nothing else to install.

- Crossly: https://crossly.net
- Create a free account: https://crossly.net/register
- MCP / AI agent guide: https://crossly.net/docs/mcp-agent
- MCP server source: https://github.com/crossly-dev/crossly-mcp
- All Crossly developer tools: https://github.com/crossly-dev

## Setup

1. Install the extension as a [dev extension](#install-as-a-dev-extension). (Zed has paused new MCP server extensions in its registry while it moves to the [official MCP registry](https://registry.modelcontextprotocol.io/), so Crossly is not listed in `zed: extensions` yet.)
2. [Create a Crossly account](https://crossly.net/register) if you do not have one.
3. [Create a personal access token](https://crossly.net/settings/api/tokens/new). Grant only the scopes the agent needs.
4. Zed opens the server's configuration modal after install. Paste the token, or add it to your Zed `settings.json`:

```jsonc
{
  "context_servers": {
    "crossly": {
      "settings": {
        "crossly_pat": "crossly_pat_live_...",
        // optional
        // "api_base_url": "https://crossly.net/api",
        // "storefront_id": "your-store-id"
      }
    }
  }
}
```

5. Open the Agent Panel. The Crossly tools are listed under the server's tools once it is running.

### Settings

| Setting | Required | Env var passed to the server | Purpose |
|---|---|---|---|
| `crossly_pat` | yes | `CROSSLY_PAT` | Personal access token (`crossly_pat_...`). Its scopes decide what the agent can do. |
| `api_base_url` | no | `CROSSLY_API_BASE_URL` | API override, default `https://crossly.net/api`. |
| `storefront_id` | no | `CROSSLY_STOREFRONT_ID` | Pin the agent to one store; default is the account's default store. |

## What the agent can do

Every Crossly seller API endpoint is a tool. The main groups:

- **Inventory**: list, read, create, edit and archive catalog items.
- **Listings**: crosspost an item to one or more marketplaces, push price/title/photo edits to live listings, delist from one or all platforms.
- **Orders and sales**: list and read orders, submit tracking, issue refunds, list sales across marketplaces.
- **Inbox and offers**: read buyer conversations, reply, accept / counter / decline offers.
- **Analytics**: sales count, revenue and fees for a period.
- **Platform accounts**: list, add and remove connected marketplace accounts.
- **Automation and webhooks**: create and remove automation rules and webhook endpoints.

Mutating tools accept an optional `idempotencyKey`, so a retried call is never applied twice. The full tool list is in the [`@crossly/mcp` README](https://github.com/crossly-dev/crossly-mcp/tree/main/seller).

## Install as a dev extension

Requires Rust installed via [rustup](https://rustup.rs).

1. Clone this repository.
2. In Zed, run `zed: install dev extension` and pick the cloned folder.

## Development

```sh
rustup target add wasm32-wasip2
cargo build --release --target wasm32-wasip2
cargo clippy --target wasm32-wasip2 -- -D warnings
```

CI runs the same build and clippy on every push.

## License

MIT, see [LICENSE](LICENSE).
