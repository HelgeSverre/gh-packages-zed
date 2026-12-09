# Odile Direct for Zed

Reach a participating business by phone number from Zed's agent: look it up,
leave a message, or book a time through Odile Direct's MCP server. Lookups
are free; without an API key, the free allowance applies.

## Install

Once accepted, find **Odile Direct** in Zed's Extensions list and install it.
For development, open Extensions, choose **Install Dev Extension**, and select
this directory. Zed installs the `mcp-remote` bridge on first use.

Optionally add your key in Zed's settings file:

```json
{
  "context_servers": {
    "odile-direct": {
      "settings": { "api_key": "YOUR_API_KEY" }
    }
  }
}
```

The bridge passes the key with the [`--header`](https://github.com/geelen/mcp-remote#custom-headers)
option as `Authorization: Bearer <key>` using an environment variable.

Zed also supports [remote MCP servers directly](https://zed.dev/docs/ai/mcp):
add `https://odilelabs.com/mcp/direct` under Settings → AI → MCP Servers.

[Developers](https://odilelabs.com/developers) · [Pricing](https://odilelabs.com/pricing)
