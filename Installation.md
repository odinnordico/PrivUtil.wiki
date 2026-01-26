# Installation

> [!IMPORTANT]
> **Do not use `go install` to install PrivUtil.**
> Because this project relies on a complex build process to embed web assets, standard `go install` is not supported and will fail. Please use the methods below.

## Prerequisites

| Requirement | Version | Notes                    |
| ----------- | ------- | ------------------------ |
| Go          | 1.21+   | For building from source |
| Node.js     | 18+     | For frontend development |
| Make        | Any     | Build automation         |

### Option 1: Download Binary (Recommended)

Download the latest release from [GitHub Releases](https://github.com/odinnordico/privutil/releases).

```bash
# Linux/macOS
curl -L https://github.com/odinnordico/privutil/releases/latest/download/privutil-linux-amd64 -o privutil
chmod +x privutil
./privutil
```

### Option 2: Build from Source

```bash
# Clone repository
git clone https://github.com/odinnordico/privutil.git
cd privutil

# Build everything
make build

# Run
./privutil
```

## Verify Installation

```bash
./privutil --version
# PrivUtil dev (built unknown)

./privutil --help
# Shows all available options
```

## Next Steps

- [Quick Start](Quick-Start) - Get up and running in 5 minutes
- [Configuration](Configuration) - Customize your setup
