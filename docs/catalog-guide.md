# Catalog Guide

## Entity Kinds

| Kind | Description | Example |
|------|-------------|---------|
| **Component** | A software component (service, website, library) | xnext-api, xnext-web |
| **API** | An API definition (OpenAPI, gRPC, AsyncAPI) | xnext-rest-api |
| **Resource** | Infrastructure (database, S3 bucket, queue) | aurora-db, timescaledb |
| **System** | A collection of related components | xnext |
| **Domain** | A business domain | xnext-iot |
| **Group** | A team or org unit | platform-team |
| **User** | A person | omarmart7 |
| **Template** | A scaffolder template | create-lambda-function |

## Entity Hierarchy

```
Domain: xnext-iot
  └── System: xnext
        ├── Component: xnext-api (service)
        ├── Component: xnext-web (website)
        ├── Component: iac-xnext-app (library)
        ├── Component: iac-xnext-shared (library)
        ├── Component: xnext-backstage (website)
        ├── API: xnext-rest-api
        ├── Resource: aurora-db
        └── Resource: timescaledb
```

## Annotations Reference

| Annotation | Purpose |
|------------|---------|
| `github.com/project-slug` | Links to GitHub repo (enables CI/CD, PRs) |
| `backstage.io/techdocs-ref` | Enables TechDocs for the entity |
| `github.com/project-slug` | GitHub Actions and PR integration |

## Multi-Environment Branches

The `iac-xnext-app` repo uses branch-per-environment:

| Branch | Environment | Terraform Workspace |
|--------|-------------|---------------------|
| `dev` | Development | dev |
| `stage` | Staging | stage |
| `prod` | Production | prod |
| `demo` | Demo | demo |

## Ownership

Components are owned by teams (Groups). Teams are synced from GitHub Organization teams. Ownership is defined in `catalog-info.yaml`:

```yaml
spec:
  owner: platform-team  # must match a Group entity name
```

## Adding a New Component

1. Create `catalog-info.yaml` in repo root
2. Add a catalog location in `app-config.production.yaml`
3. Push changes and wait for the catalog to refresh

## Adding an API Definition

Create a separate `Kind: API` entity that references the OpenAPI spec:

```yaml
apiVersion: backstage.io/v1alpha1
kind: API
metadata:
  name: my-api
spec:
  type: openapi
  owner: backend-team
  lifecycle: production
  system: xnext
  definition:
    $text: https://api.example.com/docs-json
```

Then link it from the component:

```yaml
spec:
  providesApis:
    - my-api
```
