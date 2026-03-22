# Nathaniel Koranteng
**DevOps Engineer | Site Reliability Engineer**

I specialize in designing and operating reliable, scalable production systems, with a focus on Kubernetes platforms, infrastructure automation, and reducing operational toil through system design.

kora.nathaniel@gmail.com


## Platform Engineering

I own and operate a multi-environment cloud platform supporting 50+ production services across 4 Kubernetes clusters and 6 environments, spanning AWS, Azure, and Digital Ocean. Responsibilities include platform operations, reliability engineering (99.99% uptime), infrastructure as code (Terraform, Ansible), CI/CD and GitOps workflows, observability (Prometheus, Grafana, New Relic), database management (PostgreSQL HA with PgBouncer), and cost optimization (~50% infrastructure cost reduction).


## Selected Case Studies

### PostgreSQL HA Outage and Remediation

A production PostgreSQL HA cluster suffered repeated OOM crashes after an application began inserting 23 MB+ base64-encoded images into the database, causing cascading failures across multiple business-critical services. I led the incident response, executed failover and WAL recovery, then implemented long-term remediation: restricting large uploads at the application level and migrating image storage to S3. Database performance improved by approximately 40%, and the issue has not recurred.

### Cloud Migration: Heroku to AWS

Led the migration of production workloads from Heroku to AWS to gain full control over infrastructure and reduce costs. Containerized applications for EKS, migrated databases to RDS with minimal downtime, provisioned all infrastructure with Terraform, and implemented GitOps-based deployment pipelines. Services were cut over gradually to reduce risk. Achieved ~50% infrastructure cost reduction and established the platform foundation that continues to support system growth.

### Developer Self-Service Platform (Argo CD)

Infrastructure teams had become a bottleneck for routine deployment operations because developers lacked visibility into Kubernetes workloads. I introduced Argo CD with RBAC-scoped access, giving developers a UI to view application state, rollout history, and sync status without direct cluster access. All changes flow through Git-based pull requests for auditability. This shifted the team from a gatekeeper model to a self-service platform model and significantly reduced deployment-related support requests.

### Audit Log Archival System

Audit log tables were growing rapidly, degrading query performance and increasing database memory pressure. I built an automated archival system that extracts historical records on a recurring schedule and offloads them to S3-compatible object storage, with an on-demand restoration path for retrieval when needed. Archived terabytes of audit data, eliminated manual cleanup processes, and improved overall database responsiveness.


## Web Hosting

I build and deploy WordPress-based web applications and manage the hosting infrastructure they run on, covering server administration, environment management, uptime, backups, security, and performance optimization across VPS and shared hosting environments.


## Core Skills

Kubernetes, Docker, Terraform, Ansible, Argo CD, GitOps, CI/CD (GitHub Actions), PostgreSQL, Prometheus, Grafana, New Relic, AWS, Azure, Wordpress
