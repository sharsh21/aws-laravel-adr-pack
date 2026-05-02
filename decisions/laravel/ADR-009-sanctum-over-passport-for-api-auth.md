# ADR-009: Use Laravel Sanctum Instead of Passport for API Authentication

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer
**Project:** [Project name]

---

## Context

The application exposes a REST API consumed by:
- A single-page application (SPA) on the same domain
- A mobile application (iOS/Android)
- Potential third-party integrations in the future

We need an authentication mechanism that handles both SPA (cookie-based) and mobile (token-based) clients.

## Decision

We will use **Laravel Sanctum** for API authentication across all client types.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Laravel Passport (OAuth2) | Full OAuth2 server is significant complexity for internal APIs. Requires additional database tables, token refresh logic, and a separate OAuth flow. Overkill unless we are building a public API platform for third-party developers. |
| JWT (via tymon/jwt-auth) | Stateless tokens cannot be revoked without a token blacklist (negating the stateless benefit). No first-party Laravel integration. |
| Basic Auth | Not suitable for production. No token expiry or revocation. |
| Custom token system | Reinventing what Sanctum already does well. |

## Consequences

### Positive
- Simple setup — one `php artisan vendor:publish` and two middleware registrations
- SPA authentication uses cookie-based sessions (CSRF protected) — no token storage in `localStorage`
- Mobile/API clients use plain-text personal access tokens stored in the database
- Tokens are scoped and can be revoked per-device
- No separate OAuth server — Sanctum integrates with the existing auth system
- `actingAs()` in tests works identically to session-based auth

### Negative
- Not suitable for third-party OAuth flows (Authorization Code, Client Credentials) — would require Passport if we expose a public API
- Token storage in database means a database query on every authenticated request (mitigated by caching)
- No built-in token refresh for mobile clients — expired tokens require re-login

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Third-party OAuth requirement in future | Sanctum and Passport can coexist. Add Passport later for third-party flows only. |
| Database bottleneck on token validation | Cache token lookups in Redis using a request-scoped cache key |
| Token leakage from mobile client | Implement token rotation on sensitive actions; allow users to revoke all tokens from account settings |
