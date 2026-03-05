# Plugins

## Installed Plugins

### GitHub Actions (CI/CD)

Shows pipeline runs directly in each component's CI/CD tab.

**Requires annotation:**
```yaml
metadata:
  annotations:
    github.com/project-slug: XiltriX/repo-name
```

### GitHub Pull Requests

Shows open PRs for each component.

**Requires annotation:**
```yaml
metadata:
  annotations:
    github.com/project-slug: XiltriX/repo-name
```

### API Docs

Renders OpenAPI/Swagger specs inline. Supports linking to external docs (Scalar, Redocly).

**Register an API entity:**
```yaml
apiVersion: backstage.io/v1alpha1
kind: API
metadata:
  name: xnext-api
  description: XNeXt REST API
  links:
    - url: https://dev.api.xiltrix.io/reference
      title: Scalar API Reference
    - url: https://dev.api.xiltrix.io/docs
      title: Swagger UI
spec:
  type: openapi
  lifecycle: production
  owner: backend-team
  system: xnext
  definition:
    $text: https://dev.api.xiltrix.io/docs-json
```

### TechDocs

Renders Markdown documentation from repos. Each component can have its own docs site.

**Setup per repo:**

1. Add `mkdocs.yml` to repo root
2. Create `docs/` folder with `.md` files
3. Add annotation to `catalog-info.yaml`:

```yaml
metadata:
  annotations:
    backstage.io/techdocs-ref: dir:.
```

### Kubernetes

Shows pods, deployments, and services for components running on ECS/K8s.

### GitHub Org Sync

Automatically imports all members and teams from the XiltriX GitHub Organization as User and Group entities. Syncs every hour.

## Adding New Plugins

### Backend Plugin

1. Add the package to `packages/backend/package.json`
2. Register in `packages/backend/src/index.ts`:
   ```typescript
   backend.add(import('@backstage/plugin-new-backend'));
   ```

### Frontend Plugin

1. Add the package to `packages/app/package.json`
2. Import and use in `EntityPage.tsx` or `App.tsx`
3. Add routes if needed in `App.tsx`
