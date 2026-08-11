# Building

This guide covers all build options for PrivUtil across Linux, macOS, and Windows.

> The Go build is CGO-free (`CGO_ENABLED=0`), so no C compiler is required. Always
> build through the `Makefile` — a bare `go build ./cmd/privutil` fails because the
> `//go:embed` of the frontend needs `web/dist` to be built and copied first.

> [!NOTE]
> `go install ./cmd/privutil` is disabled via build tags to prevent incomplete builds. This project requires a two-step process (build web then build Go) which is automated by the `Makefile`.

## Prerequisites

| Platform    | Requirements                                                                                                                                                    |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Linux**   | `go`, `node`, `npm`, `make`                                                                                                                                     |
| **macOS**   | `go`, `node`, `npm`, `make` (via Xcode Command Line Tools)                                                                                                      |
| **Windows** | `go`, `node`, `npm`, `make` (via [Chocolatey](https://community.chocolatey.org/packages/make) or [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install)) |

## Quick Build

```bash
make build
```

This runs:

1. `make clean` - Remove old artifacts
2. `make build-web` - Build React frontend
3. `make build-go` - Build Go binary with embedded assets

## Build Targets

### `make build`

Full clean build of frontend and backend.

```bash
make build
# Output: ./privutil binary (~25MB)
```

### `make build-web`

Build only the frontend.

```bash
make build-web
# Output: web/dist/
```

Vite copies `web/public/` (app icons, `site.webmanifest`, `theme.js`) into
`web/dist/` unchanged; those files then get embedded in the Go binary. See
[Static Assets](Architecture#static-assets).

### `make build-go`

Build only the backend (requires `web/dist` to exist).

```bash
make build-go
# Output: ./privutil
```

### `make clean`

Remove all build artifacts.

```bash
make clean
# Removes: privutil, web/dist, internal/server/dist, web/node_modules
```

## Production Build

The `Makefile` stamps the version and build date into the binary via ldflags.
Override the version explicitly for a release build:

```bash
make build BUILD_VERSION="$(git describe --tags --always)"
```

Check version:

```bash
./privutil --version
# PrivUtil v1.6.0 (built 2026-01-23)
```

## Cross-Compilation

Build for different platforms by passing `GOOS`/`GOARCH` to `make build` (this is
how the release workflow builds each target). Each run produces `./privutil`
(`privutil.exe` on Windows), so rename between builds:

```bash
# Linux AMD64
GOOS=linux GOARCH=amd64 make build && mv privutil privutil-linux-amd64

# macOS ARM64 (Apple Silicon)
GOOS=darwin GOARCH=arm64 make build && mv privutil privutil-darwin-arm64

# Windows
GOOS=windows GOARCH=amd64 make build   # produces privutil.exe
```

## Regenerate Protobuf

If you modify `proto/privutil.proto`:

```bash
make proto
```

This regenerates:

- `proto/privutil.pb.go` - Go message types
- `proto/protoconnect/privutil.connect.go` - connect-go service bindings
- `web/src/proto/*.ts` - TypeScript client

## Troubleshooting

### Frontend build fails

```bash
cd web && npm ci
```

### Missing dependencies

```bash
go mod tidy
```

### Proto regeneration fails

Ensure `protoc` is installed:

```bash
# macOS
brew install protobuf

# Ubuntu
apt install protobuf-compiler
```
