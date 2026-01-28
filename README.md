# Cloud-Infrastructure-Management-Dashboard
Overview
A self-service IaaS management dashboard that visualizes Kubernetes pod health and deployment status.

Quickstart (development)
1. Install dependencies:
   - Node >= 18, pnpm recommended
   - pnpm install

2. Run the dashboard (local):
   - cd apps/dashboard
   - cp .env.example .env
   - Set KUBECONFIG or point to cluster
   - pnpm dev

Deployment
- Build Docker image and deploy via Helm (see infra/helm/dashboard).
- CI/CD is configured in .github/workflows.

Security
- Create a Kubernetes ServiceAccount with minimal RBAC scope required (see infra/helm/templates/rbac.yaml).
- Provide kubeconfig as GitHub secret or use in-cluster service account.

Project structure
- apps/dashboard — Next.js app
- packages/ui — shared Shadcn-inspired UI components
- infra/helm — helm chart for deployment
```
