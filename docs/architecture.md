# Architecture

## XNeXt Platform Overview

The XNeXt platform is an IoT device management system running on AWS. Users interact through a React frontend and REST API, while IoT devices connect via MQTT through AWS IoT Core.

![XNeXt Platform Architecture](xnext-platform-architecture.png)

### Key Flows

- **Users** → Route 53 → CloudFront → S3 (frontend) or WAF → ALB → API (backend)
- **IoT Devices** → MQTT → IoT Core → Rules → Lambda → TimescaleDB
- **Observability** → CloudWatch → Loki Forwarder Lambda → Grafana

## Backstage Deployment

The Developer Portal runs as a single ECS Fargate task in the AWS Shared Account, with GitHub Actions CI/CD and GitHub OAuth authentication.

![Backstage Deployment](backstage-deployment.png)

### Infrastructure

| Resource | Detail |
|----------|--------|
| Cluster | `backstage` (ECS Fargate) |
| Service | `backstage` (desired count: 1) |
| Load Balancer | ALB with HTTPS (ACM cert) |
| Database | Aurora PostgreSQL Serverless v2 (Shared Account) |
| Container Registry | ECR in Shared Account |
| DNS | `backstage.xiltrix.io` → ALB |

### Environment Variables

| Variable | Source | Purpose |
|----------|--------|---------|
| `POSTGRES_HOST` | Secrets Manager | Database hostname |
| `POSTGRES_PORT` | Secrets Manager | Database port |
| `POSTGRES_USER` | Secrets Manager | Database username |
| `POSTGRES_PASSWORD` | Secrets Manager | Database password |
| `GITHUB_TOKEN` | Secrets Manager | GitHub API access (catalog, TechDocs) |
| `AUTH_GITHUB_CLIENT_ID` | Secrets Manager | OAuth App client ID |
| `AUTH_GITHUB_CLIENT_SECRET` | Secrets Manager | OAuth App client secret |

## Configuration Layering

Backstage loads configs in order — later files override earlier ones:

1. `app-config.yaml` — Base config (local dev defaults, SQLite)
2. `app-config.production.yaml` — Production overrides (PostgreSQL, GitHub OAuth, real URLs)

The Dockerfile CMD loads both:

```dockerfile
CMD ["node", "packages/backend", "--config", "app-config.yaml", "--config", "app-config.production.yaml"]
```

## Plugin Architecture

### Backend Plugins

| Plugin | Purpose |
|--------|---------|
| `plugin-app-backend` | Serves the frontend bundle |
| `plugin-auth-backend` | Authentication framework |
| `plugin-auth-backend-module-github-provider` | GitHub OAuth provider |
| `plugin-catalog-backend` | Service catalog |
| `plugin-catalog-backend-module-github-org` | GitHub Org → Users/Groups sync |
| `plugin-scaffolder-backend` | Template scaffolding |
| `plugin-techdocs-backend` | TechDocs rendering |
| `plugin-search-backend` | Search framework |
| `plugin-search-backend-module-pg` | PostgreSQL search engine |
| `plugin-kubernetes-backend` | Kubernetes integration |
| `plugin-notifications-backend` | Notifications system |
| `plugin-signals-backend` | Real-time signals |
| `plugin-permission-backend` | Permission framework |

### Frontend Plugins

| Plugin | Purpose |
|--------|---------|
| `plugin-catalog` | Catalog UI |
| `plugin-catalog-graph` | Entity relationship graph |
| `plugin-github-actions` | GitHub Actions CI/CD view |
| `plugin-github-pull-requests-board` | Pull Requests board |
| `plugin-api-docs` | API documentation viewer |
| `plugin-techdocs` | Documentation viewer |
| `plugin-scaffolder` | Template scaffolding UI |
| `plugin-search` | Search UI |
| `plugin-kubernetes` | Kubernetes dashboard |
| `plugin-notifications` | Notifications UI |
| `plugin-org` | User/Group profile cards |
