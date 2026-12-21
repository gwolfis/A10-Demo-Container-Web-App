# Security

Version 1.0.6 introduces container hardening and
updated runtime components while preserving the
existing application functionality.

## Runtime Components

| Component | Version |
|---|---|
| Debian | 13.8 (Trixie) |
| Apache | 2.4.72 |
| PHP | 8.5.14 |
| OpenSSL | 3.5.10 |

## Container Hardening

The container uses a multi-stage Docker build
to separate compilation from runtime operations.

### Build Stage

The build stage contains the development tools
required to compile the custom Apache TLS module.

### Runtime Stage

The runtime stage contains the application,
Apache, PHP, OpenSSL and the compiled TLS module.

Security improvements include:

- Multi-stage Docker build.
- Separation of compilation and runtime operations.
- Removal of unnecessary compilers and build tools.
- Removal of development packages.
- Removal of Linux kernel development headers.
- Base image pinned by SHA256 digest.
- Reduced number of installed runtime packages.

Pinning the base image improves build consistency.
The pinned digest must be updated periodically
to incorporate new security fixes.

## Vulnerability Assessment

Container images were scanned using Trivy
on December 21, 2026.

### Comparison with Previous Versions

| Metric | v1.0.2 | v1.0.5 | v1.0.6 |
|---|---:|---:|---:|
| Installed packages | 186 | 185 | 131 |
| HIGH findings | 1444 | 107 | 73 |
| CRITICAL findings | 34 | 2 | 1 |
| Total HIGH and CRITICAL | 1478 | 109 | 74 |

Compared with version 1.0.2, version 1.0.6 achieves:

- 95.0% reduction in HIGH and CRITICAL findings.
- 29.6% reduction in installed packages.
- Reduction from 34 to 1 CRITICAL finding.

!!! note "Interpreting vulnerability scan results"
    These figures represent scanner findings,
    not necessarily unique CVEs or exploitable
    vulnerabilities.

    A reduction in scanner findings does not
    directly quantify the reduction in security risk.

## Remaining Vulnerabilities

At the time of scanning, Trivy reported:

- 73 HIGH findings.
- 1 CRITICAL finding.
- No available fixes for these findings
  according to the scanner database.

The remaining CRITICAL finding was associated
with the libxml2 package.

The application does not intentionally process
user-supplied XML as part of its diagnostic
functionality. However, the vulnerability has
not been independently assessed for exploitability.

## Running Your Own Security Scan

Vulnerability databases are continuously updated.
Users are encouraged to scan the image before
deployment.

### Scan HIGH and CRITICAL Findings

```bash
trivy image \
  --scanners vuln \
  --severity HIGH,CRITICAL \
  gwolfis/a10-aadc-demo:1.0.6
```

### Scan Findings with Available Fixes

```bash
trivy image \
  --scanners vuln \
  --severity HIGH,CRITICAL \
  --ignore-unfixed \
  gwolfis/a10-aadc-demo:1.0.6
```

### Secret Scanning

The local application source directory was scanned
using Trivy before publication.

```bash
trivy fs --scanners secret .
```

No secrets were reported by this scan.

This result does not guarantee the absence
of sensitive information.

## TLS Security

The container supports TLS 1.2 and TLS 1.3,
including hybrid post-quantum key exchange.

The default self-signed RSA certificate is
intended for demonstration purposes only.

Users can provide their own TLS certificate
and private key through volume mounts.

Hybrid PQC key exchange does not imply
post-quantum certificate authentication.

## Secure Deployment Recommendations

- Deploy within isolated lab or demonstration networks.
- Restrict access using firewall rules.
- Avoid exposing diagnostic information publicly.
- Use trusted certificates where appropriate.
- Protect certificate private keys.
- Trust forwarded HTTP headers only when inserted
  or overwritten by a trusted proxy.
- Regularly scan for newly disclosed vulnerabilities.
- Update the container when security fixes become available.

## Security Limitations

!!! warning "Not intended for production"
    This application is designed for educational
    purposes, technical demonstrations and controlled
    lab environments.

    It intentionally exposes diagnostic information
    about incoming requests and TLS connections.

    Container hardening does not constitute a formal
    security certification or penetration test.

    This project is unofficial and does not include
    A10 Networks support.

