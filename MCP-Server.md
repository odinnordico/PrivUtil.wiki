# MCP Server (for AI agents)

PrivUtil exposes its offline utility tools to local LLM agents over the
[Model Context Protocol (MCP)](https://modelcontextprotocol.io). The MCP server
is served **in-process** by the same `privutil` binary — no separate server,
process, or instance is launched. It is a **Streamable HTTP** endpoint mounted at
`/mcp`, available at `http://localhost:8090/mcp` while PrivUtil is running.

There is no PrivUtil-side CLI to run: you configure the endpoint in your **agent's**
CLI/client, which connects to the URL over HTTP.

## Enabling

The endpoint is **on by default**. Toggle it with the `--mcp` flag or `MCP` env var:

```bash
./privutil                 # MCP enabled at /mcp
./privutil --mcp=false     # MCP disabled
MCP=false ./privutil       # MCP disabled
```

## Connecting an agent

Point your agent's MCP configuration at the URL. Examples:

**Claude Code**

```bash
claude mcp add --transport http privutil http://localhost:8090/mcp
```

**Generic MCP client config** (JSON)

```json
{
  "mcpServers": {
    "privutil": { "type": "http", "url": "http://localhost:8090/mcp" }
  }
}
```

**Raw HTTP** (for testing) — the endpoint speaks JSON-RPC 2.0; it is stateless, so
calls work without a prior `initialize` handshake:

```bash
curl -s http://localhost:8090/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

All tools are pure, offline computations with **no side effects** (no filesystem,
no network, no state changes):

| Tool | Description |
| ---- | ----------- |
| `calculate_hash` | MD5 / SHA-1 / SHA-256 / SHA-512 / bcrypt hash of text |
| `hmac_generate` | HMAC of a message with a secret key |
| `generate_uuid` | UUIDs (versions 1–8) |
| `base64_encode` / `base64_decode` | Base64 encode/decode (decode reports the detected MIME type) |
| `url_encode` / `url_decode` | URL/percent encode/decode |
| `base_convert` | Convert a number between bases (2, 8, 10, 16, 64) |
| `json_format` | Pretty-print, minify, or sort-keys JSON |
| `jwt_decode` | Decode a JWT header + payload (signature **not** verified) |
| `slugify` | Turn text into a URL-safe slug |
| `text_diff` | Inline (unified) diff of two texts, as HTML |

## Security & guardrails

The MCP endpoint requires **no login**, matching PrivUtil's local-first model, but
it inherits and adds several guardrails:

- **Loopback by default** — served on `127.0.0.1` unless `--host 0.0.0.0` is set.
- **Host-header allowlist** — the same DNS-rebinding defense as the rest of the
  server; a request whose `Host` isn't allowlisted gets `403`.
- **No CORS + Origin check** — cross-origin browser pages are refused; only local
  CLI/HTTP agents (which send no `Origin`) reach it.
- **Body-size limit** (4 MiB) and a **request rate limit** on the endpoint.
- **Per-tool input caps** — the underlying handlers bound their own input sizes.
- **Panic recovery** and the global 32 MiB read limit still apply.

To expose the endpoint beyond loopback (e.g. for an agent on another machine), you
must both bind publicly (`--host 0.0.0.0`) **and** allowlist the reachable host name
via `ALLOWED_HOSTS` — see [Configuration](Configuration#host-header-allowlist).
