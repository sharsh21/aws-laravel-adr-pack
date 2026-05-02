# ADR-015: Terminate SSL at the ALB Using ACM Certificates

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

HTTPS must be enforced for all traffic. SSL/TLS termination can happen at different layers:
- **ALB** — terminates SSL at the load balancer; traffic between ALB and ECS tasks is HTTP on the private network
- **ECS container** — SSL all the way from client to container (end-to-end TLS)
- **CloudFront** — SSL at the CDN edge

## Decision

We will terminate SSL at the **ALB using ACM (AWS Certificate Manager) certificates**. Traffic between ALB and ECS tasks uses HTTP over the private VPC network. HTTP traffic to port 80 is redirected to HTTPS at the ALB.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| End-to-end TLS (ALB → NGINX → PHP-FPM) | Requires managing certificates inside containers. Certificates must be rotated without container rebuild. ACM auto-renews certificates — this advantage is lost with end-to-end TLS. Adds CPU overhead in the container for TLS. Minimal security benefit on a private VPC network. |
| Self-signed certificates in containers | Browsers reject self-signed certs. ALB does not validate backend certificates by default, so this does not improve security. |
| Let's Encrypt with Certbot in containers | Certificate renewal requires a running container with internet access and DNS/HTTP challenge. Complex on Fargate. ACM handles this automatically. |

## Consequences

### Positive
- ACM certificates auto-renew — zero operational effort for certificate management
- Free for certificates used with AWS services (ALB, CloudFront)
- ALB enforces TLS 1.3 / TLS 1.2 policy — ECS containers do not need to handle cipher negotiation
- HTTP → HTTPS redirect configured in Terraform; no code changes needed in Laravel
- `APP_URL=https://...` and `FORCE_HTTPS=true` are the only Laravel config needed

### Negative
- Traffic between ALB and ECS tasks is unencrypted HTTP (acceptable on AWS private VPC; encrypted at network level by AWS)
- If compliance requires end-to-end TLS (some PCI-DSS interpretations), this architecture needs revision
- Cannot use ACM certificates outside of AWS services (e.g., if switching to a different load balancer)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| ALB → ECS traffic intercepted | This is on a private AWS VPC — traffic never traverses the internet; AWS encrypts inter-host traffic at the network layer |
| Compliance requirement for end-to-end TLS | If required, enable HTTPS on NGINX container and configure ALB to forward to port 443 on targets |
| Certificate domain mismatch | Issue ACM cert for both apex domain and wildcard (`*.domain.com`); add both to ALB listener |
