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
│   ├── src/
│   │   ├── components/     # UI components per tool
│   │   ├── lib/            # Shared utilities
│   │   ├── proto/          # Generated TypeScript clients
│   │   └── test/           # Vitest tests
│   ├── package.json
│   └── vite.config.ts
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
