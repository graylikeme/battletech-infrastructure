# CLAUDE.md

## Commands

```bash
# Terraform
cd terraform && terraform init      # download providers
cd terraform && terraform validate  # check syntax
cd terraform && terraform plan      # preview changes
cd terraform && terraform apply     # provision infrastructure
```

```bash
# Kubernetes (requires KUBECONFIG=~/.kube/battletech.yaml)
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/cert-manager.yaml
kubectl apply -f k8s/api/deployment.yaml
kubectl apply -f k8s/roster/deployment.yaml
```

There is no test suite.

## Architecture

Shared infrastructure for two application repos:
- **battletech** (GraphQL API) — deploys as `battletech-api` in the `battletech` namespace
- **battletech-roster-builder** (React SPA) — deploys as `battletech-roster` in the `battletech` namespace

### Terraform (`terraform/`)

**Provider:** Timeweb Cloud (TWC)

| Resource | File | Purpose |
|----------|------|---------|
| K8s cluster + workers | `kubernetes.tf` | Managed k0s cluster, flannel networking, 1 master + 1 worker |
| PostgreSQL | `database.tf` | Managed PG16 cluster with app user, VPC-attached |
| VPC + firewall | `network.tf` | Private 10.0.0.0/16 network, DB restricted to VPC |
| S3 bucket | `s3.tf` | Public bucket for static assets at resources.battledroids.ru |
| DNS | `dns.tf` | A records for api/roster subdomains, CNAME for resources |

State is stored locally in `terraform.tfstate` (gitignored). Secrets are in `terraform.tfvars` (gitignored). Copy `terraform.tfvars.example` to get started.

### Kubernetes (`k8s/`)

- `namespace.yaml` — `battletech` namespace
- `cert-manager.yaml` — LetsEncrypt ClusterIssuer (requires cert-manager CRDs installed first)
- `api/deployment.yaml` — API deployment, service, ingress (api.battledroids.ru)
- `roster/deployment.yaml` — Roster deployment, service, ingress (roster.battledroids.ru)

Both ingresses use nginx ingress class with cert-manager TLS.

### Related repos

- `../battletech` — API source, Dockerfile, deploy skill
- `../battletech-roster-builder` — Roster source, Dockerfile, deploy skill, asset upload script
