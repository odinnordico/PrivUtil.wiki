# Configuration

PrivUtil can be configured via CLI flags or environment variables.

## CLI Flags

| Flag              | Default                                            | Description                                                        |
| ----------------- | -------------------------------------------------- | ----------------------------------------------------------------- |
| `--port`          | `8090`                                             | Port to listen on                                                 |
| `--host`          | `127.0.0.1`                                         | Host/IP to bind to (loopback; use `0.0.0.0` for all interfaces)   |
| `--allowed-hosts` | `` (empty)                                          | Comma-separated extra `Host` header values to accept (LAN/domain) |
| `--custom-dict`   | `<user-config-dir>/privutil/custom-dictionary.txt` | Spellchecker custom-dictionary file (empty disables persistence)  |
| `--mcp`           | `true`                                             | Serve the in-process MCP endpoint at `/mcp` for local LLM agents  |
| `--log-level`     | `info`                                             | Log verbosity: `debug` or `info` only                             |
| `--version`       | -                                                  | Print version and exit                                            |
| `--help`          | -                                                  | Show help message                                                 |

> Only `debug` and `info` are valid log levels; any other value aborts startup.

### Examples

```bash
# Run on custom port (binds loopback by default)
./privutil --port 3000

# Enable debug logging
./privutil --log-level debug

# Expose on a LAN: bind all interfaces AND allow the reachable host name(s)
./privutil --host 0.0.0.0 --allowed-hosts my-host.local,192.168.1.10 --port 9000
```

## Host-Header Allowlist

By default the server only accepts requests whose `Host` header is `localhost`,
`127.0.0.1`, `::1`, or the configured `--host` value — a defense against
DNS-rebinding attacks. Any other `Host` gets `403 Forbidden`. When binding to
`0.0.0.0` for LAN or custom-domain access, add the reachable host name(s) to
`--allowed-hosts` / `ALLOWED_HOSTS`.

## Custom Dictionary

The spell checker persists user-added words to the `--custom-dict` /
`CUSTOM_DICT` file (default `<user-config-dir>/privutil/custom-dictionary.txt`,
e.g. `~/.config/privutil/custom-dictionary.txt`). Set an empty value to keep the
dictionary in memory only.

## Environment Variables

Environment variables serve as fallbacks when flags aren't provided.

| Variable        | CLI Equivalent    |
| --------------- | ----------------- |
| `PORT`          | `--port`          |
| `HOST`          | `--host`          |
| `ALLOWED_HOSTS` | `--allowed-hosts` |
| `CUSTOM_DICT`   | `--custom-dict`   |
| `MCP`           | `--mcp`           |
| `LOG_LEVEL`     | `--log-level`     |

### Example

```bash
export PORT=3000
export LOG_LEVEL=debug
./privutil
# Uses PORT=3000 and LOG_LEVEL=debug
```

## Priority Order

1. CLI flags (highest priority)
2. Environment variables
3. Default values (lowest priority)

## Theme Settings

Theme preference (dark/light) is stored in browser localStorage:

- Key: `theme`
- Values: `dark`, `light`

Toggle via the sun/moon icon in the header.
