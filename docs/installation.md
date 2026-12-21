# Installation

## Requirements

- Docker or a compatible container runtime
- Linux x86-64 (AMD64), supporting Intel and AMD processors
- Available HTTP and HTTPS ports
- Internet access to Docker Hub

## Pull the Image

```bash
docker pull gwolfis/a10-aadc-demo:1.0.6
```

Use the versioned tag for reproducible deployments.
The `latest` tag tracks the current published release.

## Run the Container

```bash
docker run -d \
  --restart unless-stopped \
  --name a10-aadc-demo \
  -p 80:80 \
  -p 443:443 \
  -e BG_COLOR="#004A9F" \
  gwolfis/a10-aadc-demo:1.0.6
```

Access the application using HTTP or HTTPS on the
Docker host.

The container generates a self-signed TLS certificate
at startup when no certificate is provided.

## Background Colors

The `BG_COLOR` environment variable allows users to
visually distinguish backend servers and data centers.

| Theme | Hex value |
|---|---|
| Dark Blue | `#004A9F` |
| Orange | `#D93B0A` |
| Pink | `#CA0A86` |
| Mid Blue | `#0541A8` |
| Purple | `#340087` |
| Green | `#107746` |

## Multiple Backend Servers

Run two containers with different background colors
to demonstrate load balancing and GSLB.

### Blue Backend

```bash
docker run -d \
  --name a10-demo-blue \
  -p 8080:80 \
  -p 8443:443 \
  -e BG_COLOR="#004A9F" \
  gwolfis/a10-aadc-demo:1.0.6
```

### Pink Backend

```bash
docker run -d \
  --name a10-demo-pink \
  -p 8081:80 \
  -p 8444:443 \
  -e BG_COLOR="#CA0A86" \
  gwolfis/a10-aadc-demo:1.0.6
```

## Custom TLS Certificates

To use your own TLS certificate and private key,
mount both files into the container.

```bash
docker run -d \
  --name a10-demo-custom-tls \
  -p 80:80 \
  -p 443:443 \
  -v "$(pwd)/certs/server.crt:/etc/apache2/ssl/server.crt:ro" \
  -v "$(pwd)/certs/server.key:/etc/apache2/ssl/server.key:ro" \
  gwolfis/a10-aadc-demo:1.0.6
```

## Docker Compose

Create a `compose.yaml` file:

```yaml
services:
  a10-aadc-demo:
    image: gwolfis/a10-aadc-demo:1.0.6
    container_name: a10-aadc-demo
    ports:
      - "80:80"
      - "443:443"
    environment:
      BG_COLOR: "#004A9F"
    restart: unless-stopped
```

Start the container:

```bash
docker compose up -d
```

Stop and remove the container:

```bash
docker compose down
```

## Troubleshooting

Check the container status:

```bash
docker ps
```

Inspect the container logs:

```bash
docker logs a10-aadc-demo
```

Test HTTP connectivity:

```bash
curl -I http://localhost
```

Test HTTPS connectivity:

```bash
curl -k -I https://localhost
```

!!! warning "Lab environments only"
    The application exposes diagnostic information.
    Do not deploy it on untrusted public networks.
    The self-signed certificate and curl -k option
    are intended for demonstration purposes only.

