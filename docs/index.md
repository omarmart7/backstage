# XiltriX Developer Portal

The XiltriX Developer Portal is built on [Backstage](https://backstage.io) by Spotify. It serves as the central hub for:

- **Service Catalog** — Track all components, APIs, and infrastructure
- **Documentation** — TechDocs rendered per component
- **CI/CD Visibility** — GitHub Actions pipeline status
- **API Reference** — OpenAPI/Swagger documentation
- **Team Ownership** — Who owns what, synced from GitHub Org
- **Search** — Full-text search across docs, catalog, and APIs

## Quick Links

| Resource | URL |
|----------|-----|
| Portal | [backstage.xiltrix.io](https://backstage.xiltrix.io) |
| GitHub Repo | [XiltriX/xnext-backstage](https://github.com/XiltriX/xnext-backstage) |

## Stack

| Component | Technology |
|-----------|-----------|
| Framework | Backstage (TypeScript) |
| Database | Aurora PostgreSQL (Shared Account) |
| Hosting | ECS Fargate |
| Auth | GitHub OAuth |
| CI/CD | GitHub Actions → ECR → ECS |
| Search | PostgreSQL-backed search engine |
