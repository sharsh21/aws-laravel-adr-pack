# ADR-019: Use Multi-Stage Docker Builds for Production Images

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

The production Docker image must be:
- Small (fast to pull, low ECR storage cost)
- Secure (no build tools, dev dependencies, or secrets in the final image)
- Fast to build in CI (reuse cached layers where possible)

## Decision

We will use a **multi-stage Docker build** with three stages: `base`, `deps`, and `release`.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Single-stage build | All build tools (Composer, npm, git) end up in the production image. Image is 2–3× larger. Security risk from unused tools. |
| Build outside Docker (CI runner) | Environment parity issues — the CI runner and production container may behave differently. Hard to reproduce locally. |
| Pre-built base image | Reduces flexibility; base image updates require a separate process. |

## Consequences

### Positive
- Final image contains only runtime dependencies — no Composer, npm, or git
- `deps` stage is cached separately — Composer install only reruns when `composer.lock` changes
- `RUN composer install` in `deps` stage is parallelizable across CI builds (layer cache)
- OPcache is warmed during build (`php artisan config:cache`, `route:cache`, `view:cache`)
- Image size is typically 150–300MB vs 600MB+ for single-stage

### Negative
- More complex Dockerfile — three stages vs one
- First build is slower (all stages from scratch); subsequent builds use cache aggressively
- `php artisan config:cache` runs at build time — environment-specific values must come from environment variables, not hardcoded config

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Config cache baked with wrong values | Never `config:cache` with `.env` present during build; all config reads must come from `env()` calls |
| Cache miss on every CI build | Mount Docker layer cache in GitHub Actions using `actions/cache` with the Dockerfile hash as key |
| Dev dependencies in production image | Run `composer install --no-dev` in `deps` stage; verify with `composer check-platform-reqs` |

## Stage Summary

```
base    → PHP 8.3-FPM + NGINX + Supervisor + PHP extensions
deps    → Copy composer.json/lock → composer install --no-dev
release → Copy vendor + app code → artisan caches → final image
```
