# Use Cases

The A10 Demo Container provides a visual and diagnostic
backend for application delivery and security demonstrations.

## Layer 4 and Layer 7 Load Balancing

Deploy multiple containers with different background colors
behind an ADC virtual server.

```text
                    Client
                       |
                    A10 ADC
                   /       \
            Blue Backend   Pink Backend
```

### Demonstration Objectives

- Validate virtual server connectivity.
- Demonstrate traffic distribution.
- Compare load balancing algorithms.
- Validate session persistence.
- Demonstrate backend failure and recovery.
- Verify health monitoring behavior.

The background color and server IP address help identify
which backend processes each request.

## Global Server Load Balancing (GSLB)

Deploy containers in separate data centers or cloud
environments, using a different color for each location.

```text
                  DNS Client
                       |
                   A10 GSLB
                   /      \
              Site A      Site B
                 |           |
              A10 ADC     A10 ADC
                 |           |
             Blue App     Pink App
```

### Demonstration Objectives

- Validate DNS-based traffic steering.
- Demonstrate geographic traffic distribution.
- Validate site availability monitoring.
- Demonstrate data center failover.
- Observe DNS caching and TTL behavior.

## Client IP Visibility

Compare client IP visibility with and without
source NAT and X-Forwarded-For insertion.

The application displays both the client IP address
visible to Apache and the received X-Forwarded-For header.

### Demonstration Objectives

- Understand the impact of source NAT.
- Validate X-Forwarded-For insertion.
- Compare direct and proxied requests.
- Verify HTTP header manipulation.

## TLS Offloading

```text
Client ---- HTTPS ---- A10 ADC ---- HTTP ---- Backend
```

TLS terminates on the ADC. Backend communication
uses unencrypted HTTP.

### Demonstration Objectives

- Demonstrate centralized TLS termination.
- Validate frontend TLS policies.
- Demonstrate hybrid PQC on the frontend.
- Display forwarded frontend TLS information,
  when available.

The backend cannot independently measure the
frontend TLS session.

## TLS Bridging

```text
Client ---- HTTPS ---- A10 ADC ---- HTTPS ---- Backend
```

The ADC terminates the frontend TLS connection
and establishes a separate backend TLS connection.

### Demonstration Objectives

- Compare frontend and backend TLS protocols.
- Compare independently negotiated cipher suites.
- Demonstrate different key exchange groups.
- Validate backend TLS encryption.

Possible demonstration scenarios:

| Frontend | Backend |
|---|---|
| Classical TLS | Classical TLS |
| Hybrid PQC | Classical TLS |
| Classical TLS | Hybrid PQC |
| Hybrid PQC | Hybrid PQC |

Each TLS connection negotiates its own cryptographic
parameters, subject to ADC and endpoint capabilities.

## TLS Passthrough

```text
Client ======== HTTPS via A10 ADC ======== Backend
```

The ADC forwards encrypted traffic without terminating
the TLS connection.

### Demonstration Objectives

- Demonstrate Layer 4 traffic forwarding.
- Validate end-to-end TLS connectivity.
- Demonstrate hybrid PQC between client and backend.
- Observe the negotiated key exchange group.

Apache directly measures the TLS session established
between the client and the backend.

## Application Security

The container can also serve as a backend application
for controlled application security demonstrations.

Example scenarios include:

- Web Application Firewall policy demonstrations.
- HTTP header inspection and manipulation.
- Request filtering and access control.
- Rate limiting and traffic management.

The application is not a deliberately vulnerable
web application or a security benchmarking tool.

## Validation Status

!!! note "Demonstration scenarios"
    These use cases describe intended deployment scenarios.

    Direct HTTP, HTTPS, TLS diagnostics and hybrid PQC
    have been successfully tested with version 1.0.6.

    ADC-specific integration scenarios require separate
    validation with the relevant ACOS version and configuration.

