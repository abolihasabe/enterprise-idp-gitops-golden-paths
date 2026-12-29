# Enterprise Internal Developer Platform (IDP) & GitOps Golden Paths

[![CI](https://github.com/abolihasabe/enterprise-idp-gitops-golden-paths/actions/workflows/ci.yml/badge.svg)](https://github.com/abolihasabe/enterprise-idp-gitops-golden-paths/actions/workflows/ci.yml)

Reference architecture for standardizing multi-cloud microservice delivery across **100+ Kubernetes clusters** and **12+ engineering teams** using **Backstage Golden Path templates**, **ArgoCD `ApplicationSet` GitOps**, **Kyverno Policy-as-Code**, and **multi-window SLO burn-rate alerting**.

> **Note:** Sanitized reference blueprint built from scratch — zero employer code or proprietary data.

---

## Architecture Overview

```mermaid
flowchart LR
  DEV["Engineering Squads<br/>(Self-Service Onboarding)"] --> BS["Backstage IDP<br/>(Golden Path Template)"]
  BS --> GH["GitHub Enterprise<br/>(Repo + CODEOWNERS + CI)"]
  GH --> ARGO["ArgoCD ApplicationSet<br/>(Cluster Generator)"]
  ARGO --> K8S["Multi-Cluster Fleet<br/>(EKS · GKE · AKS)"]
  KYV["Kyverno ClusterPolicy<br/>(Non-Root · Limits · Guardrails)"] -.->|Admission Gate| K8S
  K8S --> PROM["Prometheus SLO Rules<br/>(99.9% Multi-Window Burn Rate)"]
```

---

## Repository Structure

```text
enterprise-idp-gitops-golden-paths/
├── README.md                              # Architecture overview & adoption notes
├── backstage/
│   └── template.yaml                      # Backstage Scaffolder Golden Path template
├── gitops/
│   └── argocd-applicationset.yaml         # Multi-cluster ArgoCD ApplicationSet (automated sync/self-heal)
├── policies/
│   └── kyverno-require-nonroot.yaml       # Kyverno ClusterPolicy enforcing non-root & resource limits
└── slo/
    └── prometheus-slo-burnrate.yaml       # 99.9% SLO multi-window error-budget burn-rate alerts
```

---

## Why This Pattern Scales

- **Self-Service Over Tickets:** Backstage scaffolds every service with standard Helm manifests, `CODEOWNERS`, CI/CD hooks, and SLO labels in minutes instead of days of manual ticket handoffs.
- **Declarative Fleet Management:** One ArgoCD `ApplicationSet` reconciles workloads across environments using cluster labels (`env=prod`, `cloud=aws|gcp|azure`) with `selfHeal: true` drift protection.
- **Shift-Left Guardrails:** Kyverno enforces non-root containers and CPU/memory limits at admission time so governance scales automatically without manual PR policing.
- **Signal Over Noise:** Multi-window, multi-burn-rate SLO alerts page on-call SREs only when the 99.9% error budget is genuinely threatened.

---

## Author

**Aboli Hasabe** — DevOps Architect & Technical Leader (`10+ Years` · AWS · Azure · GCP · Kubernetes · Platform Engineering)  
[LinkedIn](https://www.linkedin.com/in/abolihasabe/) · [ahasabe02@gmail.com](mailto:ahasabe02@gmail.com)
