# ADR-011: Use Vite Instead of Laravel Mix for Frontend Asset Bundling

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, Frontend Developer
**Project:** [Project name]

---

## Context

Laravel applications require a frontend asset pipeline to compile JavaScript, TypeScript, and CSS. Laravel historically shipped with Laravel Mix (webpack-based). Since Laravel 9.1, Vite is the officially recommended tool.

## Decision

We will use **Vite** with the `laravel-vite-plugin` for all frontend asset compilation.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Laravel Mix (webpack) | Deprecated as the Laravel default. Slower HMR. webpack config is complex to customize. Community momentum has shifted entirely to Vite. |
| Webpack directly | No first-party Laravel integration. High configuration overhead. |
| Parcel | Simpler than webpack but lacks the Laravel-specific integrations that Vite provides. |

## Consequences

### Positive
- HMR (Hot Module Replacement) is near-instant vs. seconds with webpack
- First-class TypeScript support without additional configuration
- `@vite` Blade directive handles cache-busting asset URLs automatically
- Content-hashed filenames mean CloudFront/CDN cache never serves stale assets
- Actively maintained with strong Laravel community support

### Negative
- Docker build step must run `npm run build` before the container is production-ready
- Adds Node.js to the Docker build stage (not the final image — use multi-stage build)
- Breaking change from Mix: `mix()` helper replaced by `@vite()` directive

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Node.js in production image | Use Docker multi-stage build — Node only in `build` stage, not in `release` stage |
| Vite dev server exposed in production | Ensure `APP_ENV=production` is set; Vite dev server is never started in production |
| Asset manifest missing in container | Verify `public/build/manifest.json` exists as a Docker build health check |
