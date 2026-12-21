# Diagnostics

The A10 Demo Container provides live diagnostic information
for incoming HTTP and HTTPS requests.

## HTTP Diagnostics

| Field | Description |
|---|---|
| Web server name | Server name associated with the request |
| Server IP address | IP address of the backend container |
| Client IP address | Client address visible to the web server |
| X-Forwarded-For used | Indicates whether an XFF header is present |
| X-Forwarded-For header | Value of the received XFF header |
| HTTP User-Agent | Client browser or application information |
| Request URL | Requested URL |
| Date and time | Current server date and time in UTC |

## Backend TLS Diagnostics

When TLS terminates directly on Apache, the application
displays locally measured TLS connection information.

| Field | Description |
|---|---|
| TLS protocol | Negotiated TLS protocol version |
| TLS cipher | Negotiated cipher suite |
| Key exchange group | Negotiated cryptographic group |
| Key exchange type | Classical or hybrid PQC |
| Session status | Initial or resumed TLS session |
| Certificate signature | Server certificate signature algorithm |
| Certificate public key | Server certificate public key algorithm |

A custom Apache module, `mod_a10_tls`, retrieves the
negotiated key exchange group from OpenSSL.

## Frontend TLS Diagnostics

When TLS terminates on an ADC or reverse proxy,
the frontend TLS session is not directly visible
to the backend web server.

The application supports the following forwarded headers:

| HTTP header | Information |
|---|---|
| `X-SSL-Protocol` | Frontend TLS protocol |
| `X-SSL-Cipher` | Frontend TLS cipher suite |
| `X-SSL-Group` | Frontend TLS key exchange group |

These headers must be explicitly populated by the
upstream ADC or reverse proxy.

!!! important "Measured versus forwarded information"
    Backend TLS information is measured locally by Apache.
    Frontend TLS information is supplied through HTTP headers
    and is not independently verified by the application.

    Forwarded headers should only be trusted when inserted
    or overwritten by a trusted ADC or reverse proxy.

## TLS Deployment Scenarios

| Scenario | Backend TLS | Frontend TLS headers |
|---|---|---|
| Direct HTTPS | Measured | Not required |
| TLS passthrough | Measured | Not required |
| TLS offloading | Not available | Optional |
| TLS bridging | Measured | Optional |

## Testing X-Forwarded-For

```bash
curl -H "X-Forwarded-For: 192.0.2.100" \
  http://localhost
```

## Testing Forwarded TLS Headers

```bash
curl \
  -H "X-SSL-Protocol: TLSv1.3" \
  -H "X-SSL-Cipher: TLS_AES_256_GCM_SHA384" \
  -H "X-SSL-Group: X25519MLKEM768" \
  http://localhost
```

This example simulates forwarded TLS information.
It does not establish an actual TLS or PQC connection.

!!! note "ADC integration"
    The availability of frontend TLS information depends
    on the capabilities and configuration of the ADC.
    Support for exporting the negotiated PQC group must
    be verified for the specific ADC software version.

