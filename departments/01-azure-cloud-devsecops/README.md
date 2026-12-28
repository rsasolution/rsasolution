# 01 — Azure Cloud & DevSecOps

**Focus:** Repeatable Infrastructure as Code, zero-secret CI/CD, and shift-left security gates.

| Area | Stack & Deliverables |
| :--- | :--- |
| **Cloud & Networking** | Azure (Entra ID, RBAC, Key Vault, VNet, Hub-and-Spoke, Private Endpoints, AKS), AWS (IAM, S3, CloudFront) |
| **IaC Standards** | Terraform `map(object)` + `for_each`, remote state in Azure Storage with blob versioning, soft delete & locking |
| **CI/CD Pipelines** | GitHub Actions (`workflow_call` reusable masters), Azure DevOps YAML, self-hosted runners, manual approval gates |
| **Security Scanning** | OIDC federated auth, Checkov, tfsec, Trivy container/FS scans, SonarQube SAST |
