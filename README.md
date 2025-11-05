# 🌐 Multi-Cloud EKS + GKE + Cloudflare Failover Architecture

**Version:** 1.0  
**Date:** November 2025  
**Author:** DevOps Engineering Team  

---

## 🧭 Overview

This document describes a **multi-cloud, multi-region Kubernetes architecture** leveraging:

- **Amazon EKS (AWS)** — Primary and secondary regions  
- **Google Kubernetes Engine (GKE)** — Tertiary (disaster recovery) region  
- **Cloudflare Load Balancer** — Global traffic routing and failover  
- **ArgoCD** — GitOps-based multi-cluster management  
- **KEDA** — Metric-driven scaling and cross-region failover triggers  
- **Karpenter** — Dynamic node provisioning for workload elasticity  
- **Prometheus** — Centralized observability and failover health metrics  

The design ensures **high availability**, **resiliency**, and **automated disaster recovery** across cloud providers.

---

## 🌍 High-Level Architecture

| **Region** | **Cloud Provider** | **Role** | **State** | **Notes** |
|-------------|--------------------|----------|------------|------------|
| **us-east-1** | AWS | Primary | 🟢 Active | Hosts `dev`, `staging`, `production` namespaces |
| **us-west-2** | AWS | Secondary | 🟡 Warm Standby | Activates upon Region A failure |
| **europe-west1** | GCP | Tertiary (DR) | 🔴 Cold Standby | Activates only if both AWS regions fail |

---

## ⚙️ Key Components

### 1. **ArgoCD – GitOps Control Plane**

- Deployed in **Region A (EKS Primary)**  
- Manages Kubernetes manifests for all three regions using the **App of Apps** pattern  
- Syncs workloads automatically across clusters via **Workload Identity Federation**  

### 2. **Prometheus – Observability & Health Metrics**

- Each region runs a local Prometheus instance.  
- GCP uses **Google Managed Prometheus (GMP)** for federated metrics from AWS.  
- Shared metrics include:
  - `region_availability_status`
  - `api_latency_seconds`
  - `service_http_errors_total`
  - `app_replica_count`

### 3. **KEDA – Event-Driven Autoscaling & Failover**

- KEDA monitors **Prometheus metrics** to determine regional availability.  
- If AWS regions are unhealthy, KEDA in GCP triggers deployments by scaling workloads to desired replicas.  
- KEDA then triggers **Karpenter** to provision GKE nodes dynamically.

### 4. **Karpenter – Intelligent Node Provisioning**

- Active in all clusters (EKS A/B and GKE).  
- Responds instantly to pending pods by provisioning EC2/GCE nodes.  
- Reduces cost in standby clusters by scaling nodes to zero when idle.

### 5. **Cloudflare Load Balancer – Global Routing**

- Routes user traffic to the healthiest endpoint automatically.  
- Health checks run every 15 seconds against each regional ingress (ALB/GCLB).  
- Supports **latency-based routing** and **Geo DNS** for low-latency user experience.  
- Acts as cross-cloud ingress abstraction layer.

---

## 🔁 Failover Sequence

### Normal Operation
- Region A (EKS us-east-1) is active.
- Regions B and C maintain minimal idle workloads (0–1 replica).
- Cloudflare routes all traffic to Region A.

### Step 1: Regional Degradation
- Prometheus in Region B detects degraded metrics (latency, uptime) from Region A.
- KEDA in Region B activates workloads by scaling replicas and triggering Karpenter.

### Step 2: AWS Dual-Region Failure
- Managed Prometheus in GCP detects both AWS regions reporting `region_availability_status=0`.
- KEDA on GCP scales standby deployments from 0 → N replicas.
- Karpenter provisions nodes automatically.

### Step 3: Cloudflare Failover
- Cloudflare detects both AWS ALBs failing health checks.
- Traffic automatically reroutes to GCP HTTPS Load Balancer endpoint.

### Step 4: Failback
- Once AWS Region A recovers, Prometheus reports availability restored.
- KEDA on GCP scales workloads back down.
- Cloudflare resumes routing traffic to AWS Region A.

---

## 🧩 ArgoCD – App of Apps Pattern

ArgoCD in Region A deploys all clusters declaratively using a **root application**:

```
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cluster-root
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/your-org/gitops-repo.git
    targetRevision: main
    path: cluster-root
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
---
# AWS Primary
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: region-a
spec:
  source:
    path: apps/region-a
  destination:
    name: eks-primary
---
# AWS Standby
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: region-b
spec:
  source:
    path: apps/region-b
  destination:
    name: eks-secondary
---
# GCP Standby (Multi-Cloud)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: region-c
spec:
  source:
    path: apps/region-c
  destination:
    name: gke-standby
```

# 🧱 Infrastructure as Code (Terraform)
## Folder Structure
```
terraform/
├── aws/
│   ├── region-a/
│   │   ├── eks/
│   │   ├── karpenter.tf
│   │   ├── keda.tf
│   │   └── prometheus.tf
│   ├── region-b/
│   │   ├── eks/
│   │   ├── karpenter.tf
│   │   ├── keda.tf
│   │   └── prometheus.tf
│   └── networking/
│       ├── vpc.tf
│       ├── peering.tf
│       └── security-groups.tf
│
├── gcp/
│   ├── gke/
│   │   ├── main.tf
│   │   ├── karpenter.tf
│   │   ├── keda.tf
│   │   ├── prometheus.tf
│   │   └── outputs.tf
│   ├── networking/
│   │   ├── vpc.tf
│   │   ├── peering-aws.tf
│   │   └── firewall.tf
│   ├── iam/
│   │   ├── workload-identity.tf
│   │   └── service-accounts.tf
│   ├── providers.tf
│   └── outputs.tf
│
└── cloudflare/
    ├── load-balancer.tf
    ├── dns-records.tf
    └── health-checks.tf
```

## 🔍 GitOps Repository Structure
```
gitops/
├── apps/
│   ├── region-a/
│   │   ├── workloads/
│   │   │   ├── api-deployment.yaml
│   │   │   ├── frontend-deployment.yaml
│   │   │   └── ingress.yaml
│   │   ├── keda/
│   │   │   └── scaledobject.yaml
│   │   ├── karpenter/
│   │   │   └── provisioner.yaml
│   │   └── prometheus/
│   │       └── values.yaml
│   │
│   ├── region-b/
│   ├── region-c/
│   │   ├── workloads/
│   │   │   ├── api-deployment.yaml
│   │   │   └── ingress.yaml
│   │   ├── keda/
│   │   │   └── scaledobject-failover.yaml
│   │   ├── karpenter/
│   │   │   └── provisioner-gke.yaml
│   │   └── prometheus/
│   │       ├── gmp-config.yaml
│   │       └── federation.yaml
│   │
│   └── globals/
│       ├── cloudflare/
│       │   ├── lb-config.yaml
│       │   └── dns.yaml
│       └── federation/
│           └── prometheus-federation.yaml
│
└── cluster-root/
    ├── argocd-root.yaml
    └── project-default.yaml
```

## ☁️ Cross-Cloud Connectivity
- AWS ↔ GCP Connectivity

Option 1: VPC Peering (via private service connection)

Option 2: Cloudflare Tunnel for Prometheus/KEDA metric communication

- Cloudflare Load Balancer

Probes: /healthz on each ingress service

Weighted routing policy for controlled failback

## 🔒 Security and IAM
- ArgoCD uses Workload Identity Federation to access GCP without static keys.

- AWS uses IAM Roles for Service Accounts (IRSA) for KEDA, Prometheus, and Karpenter.

- GCP uses Service Accounts with limited scope for scaling and metrics ingestion.

- All Prometheus endpoints use mTLS and RBAC-based authorization.

## 📊 Monitoring and Alerting
### Key Dashboards:
- Cluster Health (per region)

- Node Autoscaling (Karpenter)

- Failover Events Timeline

- Cloudflare Traffic and Regional Status

### Key Alerts:
- region_availability_status == 0

- http_5xx_errors_total > threshold

- replica_count == 0 for critical workloads

- Prometheus federation errors

## 🔄 Failback Workflow
1. Region A (AWS) becomes healthy again.

2. Prometheus metrics in Region C reflect recovery.

3. KEDA scales GKE workloads down.

4. Karpenter terminates unused GCP nodes.

5. Cloudflare automatically reroutes traffic to Region A.

## 🧪 Testing Strategy
**Chaos Engineering:**
Simulate region downtime using kubectl drain or AWS Route53 failover tests.

**Disaster Recovery Drills:**
Quarterly multi-cloud failover simulation.

**Load Testing:**
Use k6 or Locust to validate Cloudflare routing and KEDA responsiveness.


