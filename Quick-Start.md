# Quick Start

Get PrivUtil running in under 5 minutes.

## 1. Start the Application

```bash
./privutil
```

Output:

```
2026/01/23 22:00:00 Starting PrivUtil on 127.0.0.1:8090...
```

## 2. Open in Browser

Navigate to **http://localhost:8090**

You'll see the Dashboard with all available tools.

## 3. Try Your First Tool

### Example: Format JSON

1. Click **JSON Formatter** in the sidebar
2. Paste your JSON:
   ```json
   { "name": "John", "age": 30 }
   ```
3. Click **Format**
4. Get formatted output:
   ```json
   {
     "name": "John",
     "age": 30
   }
   ```

### Example: Generate UUID

1. Click **Generators** in the sidebar
2. Select **UUID** tab
3. Choose version (v4 recommended)
4. Click **Generate**
5. Copy your UUID: `550e8400-e29b-41d4-a716-446655440000`

## 4. Customize Port (Optional)

```bash
./privutil --port 3000
```

## 5. Search Tools

Use the search bar on the Dashboard to quickly find tools:

- Type "json" → JSON Formatter
- Type "hash" → Hash Calculator
- Type "encode" → Encoders

## Next Steps

- [Features Overview](Features-Overview) - Explore all tools
- [Configuration](Configuration) - Advanced settings
