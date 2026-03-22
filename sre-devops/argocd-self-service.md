# Developer Self-Service Platform with Argo CD (GitOps)

## Overview

To improve developer productivity and reduce operational bottlenecks, I designed and implemented a self-service deployment and visibility platform using Argo CD. This enabled developers to safely interact with Kubernetes workloads without requiring direct cluster access.

---

## Environment

- Kubernetes (multi-cluster, multi-environment)
- Argo CD (GitOps deployment model)
- Git-based workflows (source of truth)
- RBAC-controlled access
- CI/CD pipelines integrated with Git

---

## Problem

Developers lacked visibility into application deployments and Kubernetes workloads.

### Challenges
- Frequent reliance on DevOps/SRE for basic operational tasks  
- Limited insight into deployment status, rollout failures, and running versions  
- High operational overhead due to repeated support requests  
- Security risks associated with granting direct cluster (`kubectl`) access  

This created a bottleneck where infrastructure teams became a gatekeeper for routine operations.

---

## Objective

Enable developers to:
- View and understand deployment state in real time  
- Perform safe, controlled operational actions  
- Troubleshoot issues independently  

While ensuring:
- No direct cluster-level access  
- Strong access control and auditability  
- Consistent deployment practices across environments  

---

## Solution

I introduced Argo CD and implemented a GitOps-based deployment model.

### Key Design Decisions

- **Git as Source of Truth**  
  All deployments and changes were managed through version-controlled repositories.

- **Argo CD for Visibility & Control**  
  Provided a UI for developers to:
  - View application state
  - Inspect rollout history
  - Monitor sync status
  - Identify failed deployments

- **RBAC Enforcement**  
  Configured role-based access to ensure:
  - Developers had visibility and limited operational capabilities  
  - No direct access to underlying cluster infrastructure  

- **Controlled Operations via GitOps**  
  All changes required pull requests, ensuring:
  - Reviewability  
  - Auditability  
  - Consistency across environments  

---

## Implementation

- Deployed and configured Argo CD across environments  
- Integrated existing CI/CD pipelines with GitOps workflows  
- Structured repositories for environment-based deployments  
- Defined RBAC roles and access policies  
- Onboarded development teams and established usage patterns  

---

## Results

- Reduced deployment-related support requests significantly
- Enabled developers to troubleshoot deployment issues independently without `kubectl` access  
- Shifted from a gatekeeper model to a self-service platform model  
- Improved deployment consistency and auditability across all environments  

---

## Key Learnings

- Giving developers controlled visibility into Kubernetes removed the biggest source of operational toil on the team  
- RBAC scoping in Argo CD required iterating with teams to find the right balance between access and safety  
- GitOps adoption was as much an organizational change as a technical one — onboarding patterns mattered as much as the tooling  