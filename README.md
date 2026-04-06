# Battletech Infrastructure

Shared infrastructure for the Battledroids platform: [api.battledroids.ru](https://api.battledroids.ru) and [roster.battledroids.ru](https://roster.battledroids.ru).

## What's here

- `terraform/` — Timeweb Cloud resources: managed K8s cluster, PostgreSQL, S3 storage, DNS, VPC + firewall
- `k8s/` — Kubernetes manifests: namespace, cert-manager issuer, per-service deployments + ingress

## Prerequisites

- [Terraform](https://www.terraform.io/) >= 1.0
- `kubectl` with kubeconfig for the cluster (`~/.kube/battletech.yaml`)
- AWS CLI (for S3 operations)

## Terraform

```bash
cd terraform
terraform init          # download TWC provider
terraform validate      # check syntax
terraform plan          # preview changes
terraform apply         # provision infrastructure
```

Copy `terraform.tfvars.example` to `terraform.tfvars` and fill in secrets before running.

## Kubernetes

Apply shared resources first, then per-service manifests:

```bash
export KUBECONFIG=~/.kube/battletech.yaml

# Shared
kubectl apply -f k8s/namespace.yaml

# cert-manager (install CRDs first, see comments in the file)
kubectl apply -f k8s/cert-manager.yaml

# Services
kubectl apply -f k8s/api/deployment.yaml
kubectl apply -f k8s/roster/deployment.yaml
```

## Application repos

- [battletech](https://github.com/graylikeme/battletech) — GraphQL API (Rust/axum)
- [battletech-roster-builder](https://github.com/graylikeme/battletech-roster-builder) — Roster generator (TypeScript/React)

Each app repo has its own `Dockerfile` and `/deploy` skill.
