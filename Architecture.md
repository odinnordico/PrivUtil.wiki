# Architecture

PrivUtil is built with a clean separation between frontend and backend.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Browser                              │
│  ┌─────────────────────────────────────────────────────┐│
│  │              React Frontend (Vite)                  ││
│  │   Dashboard │ Components │ gRPC-Web Client          ││
│  └─────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
                           │ HTTP (Connect / gRPC-Web)
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   Go Backend                             │
│  ┌──────────────────────┐  ┌──────────────────────────┐ │
│  │   HTTP Server        │  │  Connect handler (h2c)   │ │
│  │   (SPA + middleware) │  │    (API handlers)        │ │
│  └──────────────────────┘  └──────────────────────────┘ │
│  ┌──────────────────────────────────────────────────────┐│
│  │                 Embedded Assets                      ││
│  │                 (web/dist via go:embed)              ││
│  └──────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

## Directory Structure

```
privutil/
├── cmd/privutil/           # Application entry point
│   └── main.go             # CLI flags, server startup
├── internal/
│   ├── api/                # Service implementation
│   │   ├── server.go       # Server type + NewServer (functional options)
│   │   ├── connect_adapter.go  # adapts *Server to the connect handler
│   │   ├── *_handlers.go   # domain-grouped RPC handlers
│   │   ├── custom_dict.go  # spellchecker custom dictionary
│   │   └── recovery.go     # panic-recovery interceptor
│   └── server/             # HTTP server (connect over h2c)
│       └── server.go       # SPA serving, Host allowlist, CORS, CSP
├── proto/                  # Protocol Buffer definitions
│   ├── privutil.proto      # Service and message definitions
│   └── protoconnect/       # generated connect-go bindings
├── web/                    # React frontend
│   ├── public/             # Copied verbatim into web/dist (see Static Assets)
│   │   ├── favicon*.png    # 32/96/192/512 app icons
│   │   ├── favicon.ico     # multi-size ICO (16/32/48/64)
│   │   ├── apple-touch-icon.png
│   │   ├── site.webmanifest
│   │   └── theme.js        # pre-paint theme bootstrap
│   ├── src/
│   │   ├── assets/         # Bundled images (mascot.webp) — imported, hashed
│   │   ├── components/     # UI components per tool
│   │   ├── lib/            # Shared utilities
│   │   ├── proto/          # Generated TypeScript clients
│   │   └── test/           # Vitest tests
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
├── doc/                    # Source artwork (privutil.png logo, screenshots)
├── wiki/                   # Documentation
├── Makefile               # Build automation
└── README.md
```

## Technology Stack

### Backend

- **Go 1.26+**: Main language
- **connect-go (`connectrpc.com/connect`)**: RPC framework — one handler serves Connect, gRPC, and gRPC-Web
- **h2c**: cleartext HTTP/2 so native gRPC clients work without TLS
- **embed**: Static file embedding

### Frontend

- **React 19**: UI framework
- **Vite**: Build tooling
- **TypeScript**: Type safety
- **Tailwind CSS**: Styling
- **nice-grpc-web**: TypeScript gRPC client

### Protocol

- **Protocol Buffers (proto3)**: API contracts

## Request Flow

1. User interacts with a React component
2. The component calls a `nice-grpc-web` client method
3. The request hits the Go HTTP server and passes through the Host-header
   allowlist, allowlist-scoped CORS, and CSP/security-header middleware
4. The connect handler (served over h2c) routes it to the matching adapter
   method in `connect_adapter.go`
5. The handler in the relevant `internal/api/*_handlers.go` processes the request
6. The response returns through the same path

## Static Assets

Everything in `web/public/` is copied verbatim by Vite into `web/dist/`, which
`make build-go` copies into `internal/server/dist/` and `//go:embed dist/*` bakes
into the binary. Files added there ship inside the executable, so keep them small.

### App icons

`web/index.html` declares the icon set largest-first — the browser picks the best
fit, and `favicon.ico` is the fallback for consumers that only understand `.ico`:

| File | Purpose |
| ---- | ------- |
| `favicon-512x512.png` | largest PNG icon; PWA install/splash |
| `favicon-192x192.png` | Android home screen, PWA |
| `favicon-96x96.png`, `favicon-32x32.png` | browser tabs, bookmarks |
| `favicon.ico` | multi-size ICO (16/32/48/64) fallback |
| `apple-touch-icon.png` | iOS home screen (180×180) |

Source artwork lives in `doc/privutil.png`; `doc/privutil.webp` (320 px, ~25 KB)
is the README logo, kept small so the README does not pull the 1.4 MB master.
Regenerate the ICO and the README logo with ImageMagick:

```bash
magick 16.png 32.png 48.png 64.png -strip web/public/favicon.ico
magick doc/privutil.png -resize 320x -strip -quality 82 doc/privutil.webp
```

### Mascot

`web/src/assets/mascot.webp` (400 px wide, ~37 KB) is the in-app mascot, used on
the dashboard hero, the empty search-results state, and the `ErrorBoundary`
panel. Unlike `web/public/`, files under `web/src/assets/` ship only when a
component imports them, and Vite content-hashes the emitted filename.
`doc/mascot.webp` is the same rendition, used by the README so it does not pull
the 2.3 MB master. Re-derive both from the master `doc/mascot.png` with:

```bash
magick doc/mascot.png -resize 400x -strip -quality 82 web/src/assets/mascot.webp
magick doc/mascot.png -resize 400x -strip -quality 82 doc/mascot.webp
```

### Web app manifest

`web/public/site.webmanifest` carries the PWA metadata: `standalone` display,
`theme_color`/`background_color` `#131b26` (the icon's backplate), and the 192/512
icons. `internal/server/server.go` registers the MIME type in an `init()`:

```go
mime.AddExtensionType(".webmanifest", "application/manifest+json")
```

Go's MIME table has no `.webmanifest` entry, so without this `http.FileServer`
serves the manifest as `text/plain` and browsers reject it. The manifest and icons
are same-origin, so the CSP's `default-src 'self'` / `img-src 'self'` already
cover them — no CSP change is needed when adding icons.
