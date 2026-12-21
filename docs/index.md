# A10 Demo Container Web App

**Current release: v1.0.6**

A lightweight, A10 Networks branded diagnostic web application
designed for application delivery, load balancing, GSLB, TLS
offloading and post-quantum cryptography demonstrations.

## Application Preview

### Blue Backend

![A10 Demo Container v1.0.6 Blue](images/A10-Demo-106-Blue.png)

### Pink Backend

![A10 Demo Container v1.0.6 Pink](images/A10-Demo-106-Pink.png)

Different background colors make it easy to identify
individual backend servers and data centers during
load balancing and GSLB demonstrations.

## Key Features

- HTTP and HTTPS support
- Live client and server diagnostics
- X-Forwarded-For detection
- TLS 1.2 and TLS 1.3 diagnostics
- Negotiated TLS key exchange group detection
- Hybrid post-quantum cryptography (PQC)
- Separate frontend and backend TLS diagnostics
- Customizable background colors
- Rotating A10 Networks product images
- Hardened container runtime

## Runtime Components

| Component | Version |
|---|---|
| Demo application | 1.0.6 |
| Debian | 13.8 (Trixie) |
| Apache | 2.4.72 |
| PHP | 8.5.14 |
| OpenSSL | 3.5.10 |
| Architecture | Linux AMD64 |

## Quick Start

```bash
docker run -d \
  --restart unless-stopped \
  -p 80:80 \
  -p 443:443 \
  --name a10-aadc-demo \
  gwolfis/a10-aadc-demo:1.0.6
```

## Post-Quantum Cryptography

Version 1.0.6 supports hybrid post-quantum TLS key exchange
and displays the negotiated key exchange group directly
on the diagnostics page.

This allows users to distinguish classical TLS key exchange
from hybrid PQC key exchange.

## Resources

- [Docker Hub](https://hub.docker.com/r/gwolfis/a10-aadc-demo)
- [GitHub](https://github.com/gwolfis/A10-Demo-Container-Web-App)

!!! note "Disclaimer"
    This is an unofficial educational and demonstration project.
    It does not include official A10 Networks software or support
    and is not intended for production use.
