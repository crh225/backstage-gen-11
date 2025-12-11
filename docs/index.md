# backstage-gen-11

backstage-gen-11

## Live URL

**https://backstage-gen-11.chrishouse.io**


## Overview

This is a Node.js 20 microservice deployed to AKS via GitOps.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/crh225/backstage-gen-11.git
cd backstage-gen-11

# Install dependencies
npm install

# Run in development mode
npm run dev
```

## Architecture

```
backstage-gen-11/
├── src/
│   └── index.ts          # Main application entry point
├── helm/                  # Kubernetes Helm chart
│   ├── templates/
│   └── values.yaml
├── Dockerfile            # Container image definition
└── .github/workflows/    # CI/CD pipelines
```

## Health Checks

| Endpoint | Purpose |
|----------|---------|
| `/health` | Liveness probe - returns 200 if service is alive |
| `/ready` | Readiness probe - returns 200 when ready to accept traffic |

## Owner

This service is owned by **group:default/crh225**.
