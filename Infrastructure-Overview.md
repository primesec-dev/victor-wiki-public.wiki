<html><head></head><body><h1>Infrastructure Overview</h1>
<blockquote>
<p>This page describes the general infrastructure architecture, components, and operational practices used across environments.</p>
</blockquote>
<p><img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=900&amp;auto=format&amp;fit=crop" alt="Infrastructure Diagram"></p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#environments">Environments</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#cloud-provider">Cloud Provider</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#kubernetes">Kubernetes</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#databases">Databases</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#cicd">CI/CD</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#monitoring">Monitoring</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#networking">Networking</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#security">Security</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#runbooks">Runbooks</a></li>
<li><a href="https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#faq">FAQ</a></li>
</ul>
<hr>
<h2>Environments</h2>
<p>Three environments are maintained across isolated AWS accounts:</p>

Environment | AWS Account | Region | Purpose
-- | -- | -- | --
dev | 111111111111 | us-east-1 | Active development and testing
staging | 222222222222 | us-east-1 | Pre-production validation
production | 333333333333 | us-east-1 / eu-west-1 | Live traffic


<hr>
<h2>FAQ</h2>
<p><strong>Q: How do I get access to the production cluster?</strong><br>
A: Request access via the internal ticketing system. Access is granted for 4 hours maximum and requires manager approval.</p>
<p><strong>Q: Where are application logs stored?</strong><br>
A: All logs are available in OpenSearch. Use the Datadog log explorer for real-time queries.</p>
<p><strong>Q: How do I trigger a manual deployment?</strong><br>
A: Navigate to the GitHub Actions tab in the relevant repository and trigger the <code>deploy</code> workflow manually, selecting the target environment.</p>
<p><strong>Q: What do I do during an incident?</strong><br>
A: Follow the incident response runbook. Post updates in <code>#incidents</code> on Slack. Engage PagerDuty for critical issues.</p>
<p><strong>Q: Who owns this infrastructure?</strong><br>
A: The DevOps/Infrastructure team. Reach out in <code>#infra</code> for non-urgent questions.</p>
<hr>
<p><em>Last updated: March 2026 · Maintained by the Infrastructure Team</em></p></body></html># Infrastructure Overview

> This page describes the general infrastructure architecture, components, and operational practices used across environments.

![Infrastructure Diagram](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=900&auto=format&fit=crop)

---

## Table of Contents

- [[Environments](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#environments)](#environments)
- [[Cloud Provider](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#cloud-provider)](#cloud-provider)
- [[Kubernetes](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#kubernetes)](#kubernetes)
- [[Databases](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#databases)](#databases)
- [[CI/CD](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#cicd)](#cicd)
- [[Monitoring](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#monitoring)](#monitoring)
- [[Networking](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#networking)](#networking)
- [[Security](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#security)](#security)
- [[Runbooks](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#runbooks)](#runbooks)
- [[FAQ](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#faq)](#faq)

---

## Environments

Three environments are maintained across isolated AWS accounts:

| Environment | AWS Account | Region        | Purpose                        |
|-------------|-------------|---------------|--------------------------------|
| `dev`       | 111111111111| us-east-1     | Active development and testing |
| `staging`   | 222222222222| us-east-1     | Pre-production validation      |
| `production`| 333333333333| us-east-1 / eu-west-1 | Live traffic          |

Each environment is fully isolated. Credentials and access policies do not overlap between accounts.

---

## Cloud Provider

All infrastructure runs on **Amazon Web Services (AWS)**. Core services in use:

- **EKS** — managed Kubernetes clusters
- **RDS (PostgreSQL)** — relational database workloads
- **S3** — object storage for artifacts, backups, and logs
- **ECR** — private container image registry
- **IAM** — identity and access management
- **VPC** — isolated network environments per account
- **Route 53** — DNS management
- **CloudWatch** — metrics and log aggregation
- **Secrets Manager** — secrets storage and rotation

Infrastructure is provisioned and managed using **OpenTofu** (Terraform-compatible).

---

## Kubernetes

Clusters are deployed via **Amazon EKS**. Each environment runs a dedicated cluster.

### Node Autoscaling

Node provisioning is handled by **Karpenter**. NodePools are defined per workload type:

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
```

### Namespaces

| Namespace      | Purpose                        |
|----------------|--------------------------------|
| `default`      | General workloads              |
| `monitoring`   | Prometheus, Grafana, Datadog   |
| `logging`      | Fluent Bit, OpenSearch         |
| `infra`        | Cluster-level tooling          |
| `apps`         | Application services           |

### Deployment Strategy

All services use **RollingUpdate** by default:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

---

## Databases

Primary database engine is **PostgreSQL** running on **AWS RDS**.

### Configuration

| Setting              | Value         |
|----------------------|---------------|
| Engine               | PostgreSQL 15 |
| Instance class       | db.t4g.medium |
| Multi-AZ             | Yes (prod)    |
| Backup retention     | 7 days        |
| Encryption at rest   | Enabled       |
| Row Level Security   | Enabled       |

### Backup Policy

- Automated daily snapshots via RDS.
- Manual snapshots taken before all major migrations.
- Snapshots retained for 30 days in production.

### Connection

Applications connect via **SQLAlchemy** using connection pooling. Direct `psql` access to production requires VPN + IAM authentication.

```bash
# Connect via IAM token
export PGPASSWORD=$(aws rds generate-db-auth-token \
  --hostname <host> \
  --port 5432 \
  --username <user>)
psql -h <host> -U <user> -d <dbname>
```

---

## CI/CD

Pipelines are managed via **GitHub Actions**.

### Workflow Overview

```
Push to branch
    │
    ▼
Lint & Unit Tests
    │
    ▼
Build & Push Docker image → ECR
    │
    ▼
Deploy to dev (auto)
    │
    ▼
Deploy to staging (auto on merge to main)
    │
    ▼
Deploy to production (manual approval required)
```

### Image Tagging Convention

| Tag format         | Trigger              |
|--------------------|----------------------|
| `sha-<commit>`     | Every push           |
| `v1.2.3`           | Git tag              |
| `latest`           | Merge to main        |

---

## Monitoring

### Metrics

- **Datadog** is the primary observability platform.
- All EKS nodes and pods ship metrics via the Datadog Agent DaemonSet.
- Custom dashboards are maintained per service.

### Logs

- **Fluent Bit** collects container logs from all nodes.
- Logs are shipped to **OpenSearch**.
- Retention: 14 days in dev, 30 days in staging, 90 days in production.

### Alerts

| Alert                        | Severity | Channel          |
|------------------------------|----------|------------------|
| Pod CrashLoopBackOff         | Critical | PagerDuty        |
| RDS CPU > 80% (5 min)        | Warning  | Slack #infra     |
| Disk usage > 85%             | Warning  | Slack #infra     |
| Deployment failure           | Critical | PagerDuty        |
| Certificate expiry < 14 days | Warning  | Slack #infra     |

---

## Networking

Each environment operates within a dedicated **VPC**:

- CIDR blocks are non-overlapping across accounts to support VPC peering.
- Public subnets host load balancers only.
- All application and database workloads run in **private subnets**.
- Internet access for private subnets is routed through **NAT Gateways**.
- Cross-account access uses **VPC peering** or **AWS Transit Gateway**.

### DNS

- Internal services use Route 53 private hosted zones.
- Format: `<service>.<env>.internal`

---

## Security

### Access Control

- All human access to AWS is via **IAM Identity Center (SSO)**.
- Developers have read-only access to production by default.
- Elevated access requires a time-limited role assumption with approval.

### Secrets

- Application secrets are stored in **AWS Secrets Manager**.
- Kubernetes workloads access secrets via the **External Secrets Operator**.
- No plaintext secrets in code or environment variables.

### Compliance

- All S3 buckets have versioning and server-side encryption enabled.
- CloudTrail is enabled in all accounts for audit logging.
- Security Hub findings are reviewed weekly.

---

## Runbooks

| Scenario                        | Link                        |
|---------------------------------|-----------------------------|
| EKS node not joining cluster    | [[Runbook: EKS Nodes](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#)](#)     |
| RDS failover procedure          | [[Runbook: RDS Failover](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#)](#)  |
| Rollback a deployment           | [[Runbook: Rollback](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#)](#)      |
| Rotate secrets manually         | [[Runbook: Secrets](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#)](#)       |
| Increase cluster capacity       | [[Runbook: Scaling](https://claude.ai/chat/9247690b-3b90-41c0-9308-80b60b9ab94d#)](#)       |

---

## FAQ

**Q: How do I get access to the production cluster?**  
A: Request access via the internal ticketing system. Access is granted for 4 hours maximum and requires manager approval.

**Q: Where are application logs stored?**  
A: All logs are available in OpenSearch. Use the Datadog log explorer for real-time queries.

**Q: How do I trigger a manual deployment?**  
A: Navigate to the GitHub Actions tab in the relevant repository and trigger the `deploy` workflow manually, selecting the target environment.

**Q: What do I do during an incident?**  
A: Follow the incident response runbook. Post updates in `#incidents` on Slack. Engage PagerDuty for critical issues.

**Q: Who owns this infrastructure?**  
A: The DevOps/Infrastructure team. Reach out in `#infra` for non-urgent questions.

---

*Last updated: March 2026 · Maintained by the Infrastructure Team*