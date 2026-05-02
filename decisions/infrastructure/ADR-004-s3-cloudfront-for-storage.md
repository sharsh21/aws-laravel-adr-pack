# ADR-004: Use S3 + CloudFront for File Storage and Asset Delivery

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer
**Project:** [Project name]

---

## Context

The Laravel application handles user-uploaded files (images, documents) and serves compiled frontend assets (CSS, JS, images). We need a storage backend that:
- Persists files across ECS task restarts and deployments
- Serves files quickly to end users globally
- Scales without capacity planning
- Does not require a shared filesystem across ECS tasks

## Decision

We will use **S3 as the storage backend** (Laravel `FILESYSTEM_DISK=s3`) and **CloudFront as the CDN** in front of S3 for all public file delivery.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| EFS (Elastic File System) mounted to ECS tasks | Works but adds ~$0.30/GB/month vs S3's $0.023/GB. Requires NFS mount in each task. More complex Terraform. Not needed unless files must be accessed as a real filesystem. |
| Local disk on ECS tasks | Files are lost on task restart or deployment. Incompatible with multi-instance deployments. |
| EC2 instance with NFS | Significant operational overhead. Single point of failure. |
| Serving assets from the web container | Adds CPU and bandwidth load to app containers. No global distribution. |

## Consequences

### Positive
- Storage scales infinitely with no capacity planning
- CloudFront serves files from ~400 edge locations globally — low latency for end users
- S3 versioning protects against accidental deletion
- Origin Access Control (OAC) ensures files are only accessible via CloudFront, not direct S3 URLs
- Laravel's `Storage::disk('s3')` and `Storage::url()` work natively
- Lifecycle rules can automatically archive or delete old files

### Negative
- Generating temporary signed URLs for private files requires additional code
- S3 eventual consistency can cause rare issues with immediate reads after writes (99.999% durable, but propagation is not instant across regions)
- CloudFront cache invalidation costs $0.005 per path — bulk invalidations add up

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Accidental public access to private files | Block all public S3 access; use CloudFront signed URLs for sensitive files |
| CloudFront serving stale assets after deploy | Use content-hash filenames for compiled assets (Vite/Mix does this by default); invalidate only specific paths |
| S3 costs grow with stored files | Add S3 lifecycle rules to transition old uploads to Glacier; set up S3 Storage Lens for visibility |
