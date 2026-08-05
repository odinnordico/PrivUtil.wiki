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
./privutil --port 8090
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
Environment=CUSTOM_DICT=/opt/privutil/custom-dictionary.txt
ExecStart=/opt/privutil/privutil --port 8090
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

The official multi-arch image (linux/amd64 + linux/arm64) is published to GHCR.
It runs as a non-root user, sets `HOST=0.0.0.0`, and stores the spellchecker
custom dictionary under `/data` — mount a named volume to persist it:

```bash
docker run -d \
  --name privutil \
  -p 8090:8090 \
  -v privutil-data:/data \
  ghcr.io/odinnordico/privutil:latest
```

The image is cosign keyless-signed and ships an SBOM and SLSA provenance:

```bash
cosign verify ghcr.io/odinnordico/privutil:latest \
  --certificate-identity-regexp 'https://github.com/odinnordico/PrivUtil/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

#### Building a Custom Image

Prefer the maintained multi-stage `Dockerfile` in the repository root — it builds
the frontend, embeds it, cross-compiles a CGO-free binary, runs as a non-root
user with a `HEALTHCHECK`, and sets `ENV HOST=0.0.0.0` (required so a container
is reachable through `-p`, since the binary otherwise binds loopback):

```bash
docker build -t privutil .
docker run -d -p 8090:8090 -v privutil-data:/data privutil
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
          image: ghcr.io/odinnordico/privutil:latest
          ports:
            - containerPort: 8090
          env:
            - name: PORT
              value: "8090"
            # The image already sets HOST=0.0.0.0. If reached via a Service DNS
            # name or Ingress host, add those to the Host-header allowlist:
            - name: ALLOWED_HOSTS
              value: "privutil,privutil.default.svc.cluster.local"
            - name: CUSTOM_DICT
              value: "/data/custom-dictionary.txt"
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: privutil-data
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
      targetPort: 8090
  type: LoadBalancer
```

## Reverse Proxy

### Nginx

```nginx
server {
    listen 80;
    server_name privutil.example.com;

    location / {
        proxy_pass http://localhost:8090;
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
    reverse_proxy localhost:8090
}
```

> **Host-header allowlist behind a proxy.** PrivUtil rejects any `Host` header
> not in its allowlist (a DNS-rebinding defense). A proxy forwarding the public
> host (nginx `proxy_set_header Host $host`, Caddy by default) will send
> `privutil.example.com`, which is rejected with `403`. Fix it by either adding
> the public host to the allowlist (`ALLOWED_HOSTS=privutil.example.com`) or
> rewriting the upstream `Host` to `localhost` (e.g. nginx
> `proxy_set_header Host localhost;`).

## Health Checks

PrivUtil serves the embedded SPA and its connect/gRPC RPCs on the same port, so a
simple HTTP GET works (the official image already includes a `HEALTHCHECK`):

```bash
curl http://localhost:8090/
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

1. **Network**: The binary binds loopback (`127.0.0.1`) by default. Exposing it
   requires `--host 0.0.0.0` **and** listing the reachable host name(s) in
   `--allowed-hosts` / `ALLOWED_HOSTS` (the Host-header allowlist blocks
   everything else, including DNS-rebinding). CORS is scoped to the allowlisted
   hosts and a strict CSP is sent — there is no wildcard access.

2. **Firewall**: Restrict access to port 8090.

3. **TLS**: Use a reverse proxy (Nginx, Caddy) for HTTPS (see the Host-header
   note above).

4. **Supply chain**: Release images are cosign keyless-signed and ship an SBOM
   and SLSA provenance — verify with `cosign verify` (see above) before deploying.
