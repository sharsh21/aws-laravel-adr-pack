# ADR Index

| ADR | Title | Category | Status |
|-----|-------|----------|--------|
| [ADR-001](infrastructure/ADR-001-ecs-fargate-over-ec2.md) | Use ECS Fargate Instead of EC2 | Infrastructure | Accepted |
| [ADR-002](infrastructure/ADR-002-rds-mysql-over-aurora.md) | Use RDS MySQL Over Aurora | Infrastructure | Accepted |
| [ADR-003](infrastructure/ADR-003-elasticache-redis-over-memcached.md) | Use ElastiCache Redis Over Memcached | Infrastructure | Accepted |
| [ADR-004](infrastructure/ADR-004-s3-cloudfront-for-storage.md) | Use S3 + CloudFront for Storage | Infrastructure | Accepted |
| [ADR-005](infrastructure/ADR-005-single-region-multi-az.md) | Single-Region, Multi-AZ Architecture | Infrastructure | Accepted |
| [ADR-006](infrastructure/ADR-006-terraform-over-cloudformation.md) | Use Terraform Over CloudFormation | Infrastructure | Accepted |
| [ADR-007](laravel/ADR-007-sqs-over-redis-for-queues.md) | Use SQS Over Redis for Queues | Laravel | Accepted |
| [ADR-008](laravel/ADR-008-ses-for-email.md) | Use Amazon SES for Email | Laravel | Accepted |
| [ADR-009](laravel/ADR-009-sanctum-over-passport-for-api-auth.md) | Use Sanctum Over Passport for Auth | Laravel | Accepted |
| [ADR-010](laravel/ADR-010-separate-worker-container.md) | Run Workers as Separate ECS Service | Laravel | Accepted |
| [ADR-011](laravel/ADR-011-vite-over-mix-for-assets.md) | Use Vite Over Laravel Mix | Laravel | Accepted |
| [ADR-012](security/ADR-012-ssm-parameter-store-for-secrets.md) | Use SSM Parameter Store for Secrets | Security | Accepted |
| [ADR-013](security/ADR-013-iam-least-privilege-task-roles.md) | Least-Privilege IAM Roles per ECS Task | Security | Accepted |
| [ADR-014](security/ADR-014-private-subnets-for-compute.md) | Place Compute in Private Subnets | Security | Accepted |
| [ADR-015](security/ADR-015-acm-ssl-termination-at-alb.md) | SSL Termination at ALB via ACM | Security | Accepted |
| [ADR-016](cicd/ADR-016-github-actions-over-codepipeline.md) | Use GitHub Actions Over CodePipeline | CI/CD | Accepted |
| [ADR-017](cicd/ADR-017-ecr-for-container-registry.md) | Use ECR as Container Registry | CI/CD | Accepted |
| [ADR-018](cicd/ADR-018-zero-downtime-deploy-strategy.md) | Rolling Deploy with Circuit Breaker | CI/CD | Accepted |
| [ADR-019](cicd/ADR-019-multi-stage-docker-build.md) | Multi-Stage Docker Builds | CI/CD | Accepted |
