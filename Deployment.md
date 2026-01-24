# Deployment

PrivUtil is designed for simple deployment as a single binary.

## Deployment Options

### Option 1: Binary Deployment

The simplest approach - just copy and run the binary.

```bash
# Build production binary
make build

# Copy to server
scp privutil user@server:/opt/privutil/

# Run
ssh user@server
cd /opt/privutil
./privutil --port 8080
```

### Option 2: Systemd Service

Create `/etc/systemd/system/privutil.service`:

```ini
[Unit]
Description=PrivUtil Developer Utilities
After=network.target

[Service]
Type=simple
User=privutil
WorkingDirectory=/opt/privutil
ExecStart=/opt/privutil/privutil --port 8080
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable privutil
sudo systemctl start privutil
sudo systemctl status privutil
```

### Option 3: Docker

#### Using Pre-built Image

```bash
docker run -d \
  --name privutil \
  -p 8080:8080 \
  odinnordico/privutil
```

#### Building Custom Image

Create `Dockerfile`:

```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY . .
RUN apk add --no-cache nodejs npm make
RUN make build

FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/privutil .
EXPOSE 8080
CMD ["./privutil"]
```

Build and run:

```bash
docker build -t privutil .
docker run -d -p 8080:8080 privutil
```

### Option 4: Kubernetes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: privutil
spec:
  replicas: 1
  selector:
    matchLabels:
      app: privutil
  template:
    metadata:
      labels:
        app: privutil
    spec:
      containers:
        - name: privutil
          image: odinnordico/privutil:latest
          ports:
            - containerPort: 8080
          env:
            - name: PORT
              value: "8080"
---
apiVersion: v1
kind: Service
metadata:
  name: privutil
spec:
  selector:
    app: privutil
  ports:
    - port: 80
      targetPort: 8080
  type: LoadBalancer
```

## Reverse Proxy

### Nginx

```nginx
server {
    listen 80;
    server_name privutil.example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Caddy

```
privutil.example.com {
    reverse_proxy localhost:8080
}
```

## Health Checks

PrivUtil serves static files and gRPC, so a simple HTTP check works:

```bash
curl http://localhost:8080/
# Returns HTML if healthy
```

## Monitoring

### Logs

```bash
./privutil --log-level debug 2>&1 | tee privutil.log
```

### Metrics

Currently no built-in metrics endpoint. Consider using external monitoring.

## Security Considerations

1. **Network**: Bind to localhost if not public-facing

   ```bash
   ./privutil --host 127.0.0.1
   ```

2. **Firewall**: Restrict access to port 8080

3. **TLS**: Use a reverse proxy (Nginx, Caddy) for HTTPS
