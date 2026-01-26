# Configuration

PrivUtil can be configured via CLI flags or environment variables.

## CLI Flags

| Flag          | Default  | Description                             |
| ------------- | -------- | --------------------------------------- |
| `--port`      | `8090`   | Port to listen on                       |
| `--host`      | `` (all) | Host/IP to bind to                      |
| `--log-level` | `info`   | Log verbosity: debug, info, warn, error |
| `--version`   | -        | Print version and exit                  |
| `--help`      | -        | Show help message                       |

### Examples

```bash
# Run on custom port
./privutil --port 3000

# Bind to localhost only
./privutil --host 127.0.0.1 --port 8090

# Enable debug logging
./privutil --log-level debug

# Combine options
./privutil --host 0.0.0.0 --port 9000 --log-level info
```

## Environment Variables

Environment variables serve as fallbacks when flags aren't provided.

| Variable    | CLI Equivalent |
| ----------- | -------------- |
| `PORT`      | `--port`       |
| `HOST`      | `--host`       |
| `LOG_LEVEL` | `--log-level`  |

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
