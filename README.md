# sports-store-infrastructure

Terraform code for the Sports Store platform on AWS. State is stored in
Terraform Cloud (organization `Shonca`, workspace `sports-store-infrastructure`).
Default region is `us-east-1`.

## What the code creates

### Networking (`vpc.tf`)
- A VPC (`10.0.0.0/16`) across three availability zones.
- Three public and three private subnets, tagged for use by AWS load balancers.
- One shared NAT Gateway for the private subnets.

### EKS cluster (`eks.tf`)
- An EKS cluster (`sports-store-cluster`, Kubernetes 1.31) in the private subnets,
  with a public API endpoint.
- One managed node group: `t3.small` nodes, 1 to 4 nodes, 2 by default.
- Add-ons: CoreDNS, kube-proxy, VPC CNI (with prefix delegation) and the
  EKS Pod Identity Agent.
- IRSA is enabled on the cluster.

### Container registry (`ecr.tf`)
- One ECR repository per service, with scan on push enabled:
  auth, catalog, cart, order, payment, gateway and frontend.

### AWS Load Balancer Controller (`alb-controller.tf`, `pod-identity.tf`)
- Installed with Helm in `kube-system`.
- Gets its AWS permissions through an IAM role linked to its service account
  with EKS Pod Identity. The policy is in `alb-controller-policy.json`.

### Argo CD (`argocd.tf`)
- Installed with Helm in the `argocd` namespace.
- Exposed through an ALB ingress at `argocd.seansite.org`.

### External Secrets (`secrets.tf`)
- An AWS Secrets Manager secret, `sports-store/production`, holding the
  MongoDB connection strings and the JWT secret.
- An IAM policy that allows reading only that secret.
- An IRSA role with that policy, trusted by the `app-secrets-sa` service
  account in the `sports-store` namespace.
- The External Secrets Operator, installed with Helm in the
  `external-secrets` namespace.

### Monitoring (`prometheus.tf`)
- kube-prometheus-stack installed with Helm in the `monitoring` namespace:
  Prometheus (12 hour retention), Alertmanager, Grafana, kube-state-metrics
  and node-exporter.
- Grafana is exposed through an ALB ingress at `grafana.seansite.org`.

The Argo CD and Grafana ingresses share one ALB (ingress group `sportsstore`).

### OIDC roles (`github-oidc.tf`, `tfc-oidc.tf`)
- A GitHub Actions OIDC provider and an IAM role that workflows in the
  `sports-store-247` organization can assume. The role can push to ECR.
- A Terraform Cloud OIDC provider and an IAM role that the Terraform Cloud
  workspace assumes to run plans and applies.

### Team access (`iam-users.tf`)
- IAM users for the team, read from `students.yaml`, in the
  `cloudcart-devops-team` group.
- Each user gets admin access to the EKS cluster, push access to the ECR
  repositories and read-only CloudWatch access.
- A role that another AWS account can assume for read-only CloudWatch access.

## Scripts

- `build_and_push_all.sh`, `deploy_all.sh`, `destroy_all.sh`: helper scripts
  for building images, deploying and tearing down.

## Branching convention

- `feature/<short-description>` — new functionality
- `bugfix/<short-description>` — non-urgent fixes
- `hotfix/<short-description>` — urgent production fixes

All changes land on `main` via pull request with at least 1 approval (enforced by repository ruleset).

## Required Extension Declaration

**Required Extension Implemented**: AWS Secrets Manager + EKS Pod Identity / IRSA.
- We have configured AWS Secrets Manager to securely store secrets.
- We have integrated this with EKS Pod Identity using IRSA (IAM Roles for Service Accounts).
- ExternalSecrets (ESO) connects to Secrets Manager and natively syncs credentials directly into Kubernetes Secrets.

## Team

- Maxim Raikinakh - project manager
- Sean Shmilov - infrastructure and cloud
- Daniel Rusman - Docker
- David Robin - Kubernetes
