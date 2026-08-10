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

Around **70 tools** are exposed. All are pure, offline computations with **no
side effects** (no filesystem writes, no network, no server-state changes).
Binary/file RPCs and the stateful custom-dictionary RPCs are intentionally
excluded. Call `tools/list` for the authoritative, self-describing catalog with
input schemas; the categories below summarize what's available.

| Category | Tools |
| -------- | ----- |
| Hashing & crypto | `calculate_hash`, `hmac_generate`, `caesar_cipher`, `otp_generate`, `otp_validate`, `basic_auth_generate`, `generate_rsa_keypair` |
| Encoding | `base64_encode`, `base64_decode`, `url_encode`, `url_decode`, `html_encode`, `html_decode`, `base_convert`, `text_encode`, `morse_code`, `nato_phonetic` |
| Data & formats | `convert` (JSON/YAML/XML/TOML/CSV), `validate_data`, `json_format`, `json_to_go`, `sql_format`, `markdown_to_html`, `html_to_markdown` |
| Text | `text_diff`, `text_inspect`, `text_manipulate`, `text_replace`, `regex_test`, `case_convert`, `string_escape`, `string_obfuscate`, `hidden_chars`, `text_similarity`, `token_count`, `spell_check`, `slugify`, `numeronym`, `list_process` |
| Network & web | `ip_calc`, `ipv4_convert`, `ipv4_range_expand`, `url_parse`, `user_agent_parse`, `mime_lookup`, `http_status_search`, `chmod_calc` |
| Math, units & dates | `math_eval`, `percentage_calc`, `temp_convert`, `unit_convert`, `date_diff`, `date_add`, `date_format`, `date_info`, `time_convert`, `leap_year` |
| Generators | `generate_uuid`, `ulid_generate`, `generate_password`, `generate_port`, `generate_mac`, `generate_lorem` |
| Dev & misc | `jwt_decode`, `cert_parse`, `cron_explain`, `docker_run_to_compose`, `git_cheat_sheet`, `color_convert`, `svg_optimize` |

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
