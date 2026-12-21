# Post-Quantum Cryptography

The A10 Demo Container supports hybrid post-quantum
key exchange through OpenSSL 3.5.10 and TLS 1.3.

The diagnostics page displays the actual negotiated
TLS key exchange group, allowing users to verify
whether classical or hybrid PQC key exchange is used.

## Classical versus Hybrid Key Exchange

| Key exchange group | Type |
|---|---|
| X25519 | Classical |
| secp256r1 | Classical |
| X25519MLKEM768 | Hybrid PQC |
| SecP256r1MLKEM768 | Hybrid PQC |
| SecP384r1MLKEM1024 | Hybrid PQC |

Hybrid key exchange combines classical elliptic curve
cryptography with ML-KEM, a post-quantum key
encapsulation mechanism standardized by NIST in FIPS 203.

## Testing Classical TLS

Run the following command on the Docker host:

```bash
docker exec a10-aadc-demo openssl s_client \
  -connect 127.0.0.1:443 \
  -tls1_3 \
  -groups X25519 \
  -brief </dev/null
```

Expected negotiated group:

```text
X25519
```

## Testing Hybrid PQC

```bash
docker exec a10-aadc-demo openssl s_client \
  -connect 127.0.0.1:443 \
  -tls1_3 \
  -groups X25519MLKEM768 \
  -brief </dev/null
```

Expected negotiated group:

```text
X25519MLKEM768
```

These commands use the OpenSSL installation inside
the container, eliminating dependencies on the
OpenSSL version installed on the Docker host.

## Testing with a Web Browser

Open the HTTPS endpoint using a browser that
supports hybrid PQC key exchange.

If hybrid PQC is negotiated, the diagnostics page
will display information similar to:

| Field | Example value |
|---|---|
| TLS protocol | TLSv1.3 |
| TLS cipher | TLS_AES_128_GCM_SHA256 |
| Key exchange group | X25519MLKEM768 |
| Key exchange type | Hybrid PQC |
| Session status | Initial |
| Certificate signature | sha256WithRSAEncryption |
| Certificate public key | rsaEncryption |

The actual values depend on the negotiated TLS session.

## Understanding PQC Diagnostics

TLS cipher suites, key exchange groups and
certificate signature algorithms represent
different cryptographic functions.

| Function | Example |
|---|---|
| Symmetric encryption | AES-128-GCM |
| Key exchange | X25519MLKEM768 |
| Certificate authentication | RSA |

!!! important "Hybrid PQC is not full PQC authentication"
    A hybrid PQC key exchange does not imply that
    the server certificate or TLS authentication
    also uses post-quantum cryptography.

    The default demonstration certificate uses RSA.

## Apache TLS Group Detection

Standard Apache TLS diagnostics provide information
about the negotiated protocol and cipher suite.

The custom `mod_a10_tls` Apache module extends
these diagnostics by retrieving the negotiated
key exchange group through the OpenSSL API:

```c
SSL_get0_group_name()
```

This allows the application to report the negotiated
group rather than infer PQC usage from the cipher suite.

## ADC Integration

The container can be used to demonstrate:

- Hybrid PQC with direct HTTPS
- Hybrid PQC with TLS passthrough
- Frontend hybrid PQC with TLS offloading
- Independent frontend and backend key exchange
  with TLS bridging

When TLS terminates on an ADC, frontend TLS
information must be supplied by the ADC through
HTTP headers or verified using ADC diagnostics.

## Validation Status

| Test | Status |
|---|---|
| Classical X25519 key exchange | Passed |
| Hybrid X25519MLKEM768 key exchange | Passed |
| Negotiated group displayed in HTML | Passed |
| Browser-based hybrid PQC | Passed |
| ADC TLS passthrough integration | Pending |
| ADC TLS offloading integration | Pending |
| ADC TLS bridging integration | Pending |

## References

- [NIST FIPS 203 - ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [OpenSSL 3.5 Documentation](https://docs.openssl.org/3.5/)

