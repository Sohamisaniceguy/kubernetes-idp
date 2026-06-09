# Kubernetes Internal Developer Platform (IDP)

A production-grade platform where developers self-serve secure deployments and security is enforced automatically at every layer.

## What this builds

- Developers push to Git → CI scans → ArgoCD deploys (no direct kubectl in production)
- Every team gets an isolated namespace: RBAC, NetworkPolicies, ResourceQuotas — provisioned in one command
- HashiCorp Vault manages all secrets — zero static credentials in the cluster
- OPA Gatekeeper blocks non-compliant workloads at the API server before they run
- 4-service reference app (auth, orders, payments, inventory) runs on the full platform

## Project structure

```
phase1-namespace-factory/   — Tenant provisioner: ./provision.sh team-alpha creates a full secure namespace
phase2-network-security/    — Default deny-all + explicit allow rules + NGINX Ingress
phase3-gatekeeper/          — OPA Gatekeeper with 5 enforced policy constraints
phase4-gitops/              — ArgoCD + GitHub Actions + Trivy + cosign
phase5-secrets/             — HashiCorp Vault + cert-manager + External Secrets Operator
phase6-reference-app/       — 4-service microservices app (auth, orders, payments, inventory)
phase7-compliance/          — kube-bench + audit logging + compliance dashboard
docs/                       — Architecture diagrams, threat model
```

## Learning track

This project follows an 8-step learn-while-building curriculum tracked in Notion.
Each step teaches a Kubernetes/security concept by having you build the next layer of the platform.

## Prerequisites

- Docker installed
- kind or minikube for local cluster
- kubectl, helm
- GitHub account (for GitOps pipeline)

## Status

| Phase | Status |
|-------|--------|
| Phase 1 — Namespace Factory | Not started |
| Phase 2 — Network Security | Not started |
| Phase 3 — OPA Gatekeeper | Not started |
| Phase 4 — GitOps Pipeline | Not started |
| Phase 5 — Secrets & Certs | Not started |
| Phase 6 — Reference App | Not started |
| Phase 7 — Compliance | Not started |
