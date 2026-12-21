# A10 Demo Container Web App

**Current release: v1.0.6**

A lightweight, A10 Networks branded diagnostic web application designed for ADC, load balancing, GSLB, TLS offloading and post-quantum cryptography demonstrations.

## Application Preview

![A10 Demo Container v1.0.6](docs/images/A10-Demo-106-Blue.png)

## Features

- Apache 2.4.72, PHP 8.5.14 and OpenSSL 3.5.10
- HTTP and HTTPS support
- Client and server IP address diagnostics
- X-Forwarded-For detection
- TLS 1.2 and TLS 1.3 diagnostics
- Negotiated TLS key exchange group detection
- Hybrid PQC support, including X25519MLKEM768
- Separate backend TLS and forwarded frontend TLS diagnostics
- Customizable background colors
- Rotating A10 Networks product images
- Hardened container runtime using a multi-stage build

## Quick Start

```bash
docker run -d \
  --restart unless-stopped \
  -p 80:80 \
  -p 443:443 \
  -e BG_COLOR="#004A9F" \
  --name a10-aadc-demo \
  gwolfis/a10-aadc-demo:1.0.6
```

## Docker Hub

https://hub.docker.com/r/gwolfis/a10-aadc-demo

## Documentation

https://a10-demo-container-web-app.readthedocs.io

## Disclaimer

This is an unofficial educational and demonstration project. It does not include official A10 Networks software or support and is not intended for production use.