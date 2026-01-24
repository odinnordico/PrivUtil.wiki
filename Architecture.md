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
                           │ HTTP/gRPC-Web
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   Go Backend                             │
│  ┌──────────────────────┐  ┌──────────────────────────┐ │
│  │   HTTP Server        │  │    gRPC Server           │ │
│  │   (static files)     │  │    (API handlers)        │ │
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
│   ├── api/                # gRPC service implementation
│   │   ├── grpc_server.go  # All RPC handlers
│   │   └── grpc_server_test.go
│   └── server/             # HTTP/gRPC-Web wrapper
│       └── server.go       # Static file serving, routing
├── proto/                  # Protocol Buffer definitions
│   └── privutil.proto      # Service and message definitions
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

- **Go 1.21+**: Main language
- **gRPC**: High-performance RPC framework
- **grpc-web**: Browser-compatible gRPC wrapper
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

1. User interacts with React component
2. Component calls gRPC-Web client method
3. Request goes to Go backend via HTTP
4. `grpcweb.WrapServer` translates to native gRPC
5. Handler in `grpc_server.go` processes request
6. Response returns through the same path
