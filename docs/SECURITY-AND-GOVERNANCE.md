# Security & Governance Baseline

- **Branching:** `feature/*` → `develop` → Pull Request → `main` with semantic version tags (`vX.Y.Z`).
- **Identity:** Federated OIDC replaces long-lived static secrets wherever supported.
- **Scanning:** Automated IaC (`Checkov`/`tfsec`), SAST (`SonarQube`/`CodeQL`), SCA (`Trivy`), and secret scanning.
- **Confidentiality:** Zero client credentials, proprietary schemas, or production data in public repositories.
