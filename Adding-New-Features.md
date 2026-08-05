# Adding New Features

This guide explains how to add a new tool to PrivUtil.

## Overview

Adding a new tool requires changes in three areas:

1. **Proto**: Define the RPC method and messages
2. **Backend**: Implement the Go handler
3. **Frontend**: Create the React component

## Step 1: Define Protocol Buffers

Edit `proto/privutil.proto`:

```protobuf
// Add message types
message MyToolRequest {
  string input = 1;
  // ... other fields
}

message MyToolResponse {
  string output = 1;
  string error = 2;
}

// Add RPC method to service
service PrivUtilService {
  // ... existing methods
  rpc MyTool(MyToolRequest) returns (MyToolResponse);
}
```

Regenerate code:

```bash
make proto
```

## Step 2: Implement Backend Handler

Add the method to the appropriate domain-grouped `internal/api/*_handlers.go`
file (e.g. `text_handlers.go`), then add the matching adapter method in
`internal/api/connect_adapter.go`:

```go
func (s *Server) MyTool(ctx context.Context, req *pb.MyToolRequest) (*pb.MyToolResponse, error) {
    // Input validation
    if req.Input == "" {
        return &pb.MyToolResponse{Error: "Input is required"}, nil
    }

    // Processing logic
    result := processMyTool(req.Input)

    return &pb.MyToolResponse{Output: result}, nil
}

func processMyTool(input string) string {
    // Your logic here
    return input
}
```

## Step 3: Add Backend Tests

Add a `_test.go` alongside your handler (e.g. `internal/api/text_handlers_test.go`):

```go
func TestMyTool(t *testing.T) {
    s := NewServer()
    ctx := context.Background()

    tests := []struct {
        name      string
        input     string
        wantError bool
    }{
        {"valid input", "hello", false},
        {"empty input", "", true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            resp, err := s.MyTool(ctx, &pb.MyToolRequest{Input: tt.input})
            if err != nil {
                t.Fatalf("MyTool() error = %v", err)
            }
            if tt.wantError && resp.Error == "" {
                t.Error("Expected error")
            }
        })
    }
}
```

Run tests:

```bash
make test-backend
```

## Step 4: Create Frontend Component

Create `web/src/components/MyTool.tsx`:

```tsx
import { useState } from "react";
import { MyToolRequest } from "../proto/proto/privutil";
import { client } from "../lib/client";
import { Wrench } from "lucide-react";

export function MyTool() {
  const [input, setInput] = useState("");
  const [output, setOutput] = useState("");
  const [error, setError] = useState("");

  const process = async () => {
    try {
      const resp = await client.myTool(MyToolRequest.create({ input }) as any);
      if (resp.error) {
        setError(resp.error);
      } else {
        setOutput(resp.output);
        setError("");
      }
    } catch (e) {
      setError("Request failed");
    }
  };

  return (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold flex items-center gap-2">
        <Wrench className="w-6 h-6 text-kawa-400" />
        My Tool
      </h2>

      <p className="text-gray-400">Description of what this tool does.</p>

      <textarea
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="Enter input..."
        className="w-full h-32 bg-gray-800 text-white p-4 rounded-lg"
      />

      <button onClick={process} className="px-4 py-2 bg-kawa-500 rounded">
        Process
      </button>

      {error && <div className="text-red-400">{error}</div>}
      {output && <pre className="bg-gray-800 p-4 rounded">{output}</pre>}
    </div>
  );
}
```

## Step 5: Add Route

Edit `web/src/App.tsx`:

```tsx
import { MyTool } from "./components/MyTool";

// Add route inside <Routes>
<Route path="my-tool" element={<MyTool />} />;
```

## Step 6: Add Navigation

Edit `web/src/lib/nav.ts`:

```tsx
import { Wrench } from "lucide-react";

export const navItems = [
  // ... existing items
  {
    name: "My Tool",
    icon: Wrench,
    path: "/my-tool",
    description: "Description for dashboard card",
  },
];
```

## Step 7: Build and Test

```bash
make build
./privutil
```

Navigate to http://localhost:8090/my-tool

## Checklist

- [ ] Proto message types defined
- [ ] RPC method added to service
- [ ] `make proto` run successfully
- [ ] Backend handler implemented
- [ ] Backend tests written (aim for 80%+)
- [ ] Frontend component created
- [ ] Route added to App.tsx
- [ ] Navigation entry added
- [ ] Build succeeds
- [ ] Manual testing complete
