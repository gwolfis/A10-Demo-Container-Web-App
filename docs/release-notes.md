# Release Notes

## Version 1.0.6

**Release date: December 21, 2026**

**Status: Public release**

This release introduces updated runtime components,
hybrid post-quantum cryptography diagnostics,
an improved user interface and container hardening.

### Post-Quantum Cryptography

- Added hybrid PQC key exchange support through
  OpenSSL 3.5.10.
- Introduced the custom Apache module `mod_a10_tls`.
- Added negotiated TLS key exchange group detection.
- Added classical and hybrid PQC classification.
- Added TLS session status diagnostics.
- Added certificate signature and public key information.
- Separated measured backend TLS information from
  forwarded frontend TLS information.
- Added support for the `X-SSL-Group` HTTP header.

### Runtime Updates

| Component | Previous release | Current release |
|---|---|---|
| Debian | 13.1 | 13.8 |
| Apache | 2.4.65 | 2.4.72 |
| PHP | 8.2.29 | 8.5.14 |
| OpenSSL | 3.5.1 | 3.5.10 |

### Security and Container Hardening

- Introduced a multi-stage Docker build.
- Isolated Apache module compilation from the runtime.
- Removed unnecessary compilers and development tools.
- Removed Linux kernel development headers.
- Pinned the base image by SHA256 digest.
- Reduced installed packages from 186 to 131.
- Reduced HIGH and CRITICAL Trivy findings by 95%
  compared with version 1.0.2.

See the [Security](security.md) page for scan results,
remaining findings and security limitations.

### User Interface

- Updated A10 Networks branding.
- Introduced a white A10 logo.
- Updated product slideshow images.
- Increased slideshow image size.
- Added the application version to the diagnostics page.
- Restored server date and time information in UTC.
- Improved TLS diagnostic information.

The existing `BG_COLOR` environment variable remains
available for load balancing and GSLB demonstrations.

### Validation

| Test | Result |
|---|---|
| HTTP connectivity | Passed |
| HTTPS connectivity | Passed |
| TLS 1.2 | Passed |
| TLS 1.3 | Passed |
| X-Forwarded-For processing | Passed |
| Forwarded TLS headers | Passed |
| Classical X25519 key exchange | Passed |
| Hybrid X25519MLKEM768 key exchange | Passed |
| Negotiated group displayed in HTML | Passed |
| Browser-based hybrid PQC | Passed |
| Custom background colors | Passed |
| Automated smoke tests | Passed |
| ADC-specific integration tests | Pending |

### Availability

The container is available on Docker Hub for
the Linux AMD64 architecture.

```bash
docker pull gwolfis/a10-aadc-demo:1.0.6
```

The current release is also available through
the `latest` tag.

### Known Limitations

- Native ARM64 images are not currently published.
- The default TLS certificate uses RSA.
- Hybrid PQC key exchange does not provide
  post-quantum certificate authentication.
- Frontend TLS headers depend on upstream
  ADC or reverse proxy capabilities.
- Unfixed vulnerabilities remain in runtime packages.
- The application is intended for demonstration
  and educational environments only.

## Internal Development Releases

### Version 1.0.5

- Introduced negotiated TLS group detection.
- Added the custom Apache TLS module.
- Added hybrid PQC diagnostics.
- Separated frontend and backend TLS information.
- Restored date and time diagnostics.
- Extended automated smoke tests.

### Version 1.0.4

- Updated the A10 logo and branding.
- Increased slideshow image size.
- Added application version information.
- Improved TLS protocol and cipher presentation.

### Version 1.0.3

- Updated the underlying runtime components.
- Updated A10 Networks product images.
- Preserved existing application functionality.

Versions 1.0.3 through 1.0.5 were internal development
releases and were not published on Docker Hub.

## Previous Public Releases

The previous public versions remain available
on Docker Hub for reference and compatibility.

| Version | Docker Hub tag |
|---|---|
| 1.0.2 | `gwolfis/a10-aadc-demo:1.0.2` |
| 1.0.1 | `gwolfis/a10-aadc-demo:1.0.1` |

Users are encouraged to use the current release.

## Support

This is an unofficial educational and demonstration
project. No official A10 Networks support is provided.

