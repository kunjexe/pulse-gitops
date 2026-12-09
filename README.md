# Pulse GitOps

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

GitOps infrastructure for the [Pulse platform](https://github.com/kunjexe/pulse-platform). This repo is the single source of truth for everything that runs in the cluster — Helm charts, ArgoCD applications, Terraform modules, and monitoring config.

## What's in here

```
├── helm-charts/          # One chart per service
│   ├── api-gateway/
│   ├── user-service/
│   ├── post-service/
│   ├── feed-service/
│   ├── media-service/
│   ├── notification-service/
│   └── infra/            # Grafana dashboards, alerting rules, ServiceMonitors
├── argocd/
│   └── applications/     # ArgoCD Application manifests (one per service)
└── terraform/
    ├── environments/dev/
    └── modules/
        ├── networking/   # VPC, subnets
        ├── eks/          # EKS cluster config
        ├── databases/    # RDS / data stores
        └── storage/      # S3 / persistent storage
```

## How it works

1. **Developers push code** to the [pulse-platform](https://github.com/kunjexe/pulse-platform) repo
2. **CI builds and tags** a new Docker image
3. **Image tag is updated** in the Helm chart's `values.yaml` in this repo
4. **ArgoCD detects the change** and syncs the new version to the cluster — auto-prune, self-heal, with retry backoff

Each service gets its own Helm chart with:
- Deployment with configurable replicas and resource limits
- HorizontalPodAutoscaler
- Service + ServiceMonitor (Prometheus scraping)
- Health/readiness probes

## Infrastructure

Terraform provisions the underlying AWS infrastructure:
- **VPC** with public subnets across 2 AZs
- **EKS 1.29** cluster with managed node groups (`t3.medium`)
- **Database** and **storage** modules for the data layer

## Monitoring

The `helm-charts/infra/` directory contains:
- Grafana dashboard JSON for service-level metrics
- Prometheus alerting rules
- ServiceMonitor definitions for each microservice

## Tech stack

Helm · ArgoCD · Terraform · AWS EKS · Kubernetes · Prometheus · Grafana
