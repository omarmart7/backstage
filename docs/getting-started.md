# Getting Started

## Accessing the Portal

1. Go to [backstage.xiltrix.io](https://backstage.xiltrix.io)
2. Click **Sign in with GitHub**
3. Authorize the XiltriX OAuth App
4. You're in — your GitHub username maps to your Backstage identity

## Authentication

The portal uses **GitHub OAuth**. Your GitHub username must match a User entity in the catalog. Users are automatically synced from the XiltriX GitHub Organization every hour.

## Navigation

| Section | Path | Description |
|---------|------|-------------|
| Catalog | `/catalog` | Browse all components, APIs, resources |
| Create | `/create` | Scaffolder templates for new projects |
| API Docs | `/api-docs` | Explore registered API definitions |
| Tech Docs | `/docs` | Documentation rendered from repos |
| Search | `/search` | Full-text search across everything |
| Notifications | `/notifications` | System notifications |
| Settings | `/settings` | User preferences and auth info |

## Local Development

```bash
# Clone the repo
git clone git@github.com:XiltriX/xnext-backstage.git
cd xnext-backstage

# Install dependencies
yarn install

# Start in development mode (uses SQLite in-memory)
yarn dev
```

This starts both frontend (port 3000) and backend (port 7007) in development mode with hot reload.

## Adding Your Component

To register a component in Backstage, add a `catalog-info.yaml` to your repo root:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: my-service
  description: Short description of the service
  annotations:
    github.com/project-slug: XiltriX/my-repo
    backstage.io/techdocs-ref: dir:.
spec:
  type: service        # service | website | library
  owner: platform-team # must match a Group entity
  lifecycle: production
  system: xnext
```

Then add a catalog location in `app-config.production.yaml`:

```yaml
catalog:
  locations:
    - type: url
      target: https://github.com/XiltriX/my-repo/blob/main/catalog-info.yaml
```
