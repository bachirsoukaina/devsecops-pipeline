# DevSecOps CI/CD Pipeline — Shift-Left Security Gates (AWS / EKS, Terraform)

> **Warning — deliberately vulnerable lab project.** The application and the Terraform code contain intentional weaknesses (vulnerable dependencies, injection flaws, hard-coded demonstration secrets, publicly exposed cloud resources) so that the security controls have something to detect. Do not deploy it or run `terraform apply` against a real account.

## Project Overview

A GitHub Actions pipeline that runs six categories of security controls against a small Spring Boot / React application, its container image and its infrastructure-as-code. This is a learning project, not a production system.

## Security Objectives

- Detect security issues early, on every push and pull request ("shift-left").
- Cover source code, dependencies, secrets, container image, infrastructure-as-code and the running application.
- Report a failed pipeline whenever any control fails.

## Architecture

```mermaid
flowchart LR
    P[Push / pull request] --> S[GitLeaks<br/>secrets]
    P --> A[SonarQube / SonarCloud<br/>SAST]
    P --> D[OWASP Dependency-Check<br/>SCA]
    P --> C[Trivy<br/>container image]
    P --> I[Checkov<br/>IaC]
    S & A & D & C & I --> Z[OWASP ZAP<br/>DAST]
    Z --> R[Summary job<br/>fails if any control failed]
```

The first five jobs run in parallel. The DAST job starts after them, whatever their result, and scans the backend started locally on the CI runner. The workflow has no image publishing or deployment stage.

Workflow triggers: push to `main` and `test-security-pipeline`, pull requests to `main`.

## Technology Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.5, Spring Security, Spring Data JPA, H2 |
| Frontend | React 19, served by Nginx |
| Containers | Docker (multi-stage builds) |
| Orchestration | Kubernetes manifests |
| Infrastructure-as-code | Terraform, AWS provider (VPC, public subnets, IAM roles, EKS 1.31 cluster and node group) |
| CI/CD | GitHub Actions |

## Security Gates

| Control | Tool | Scope | Job fails when |
|---|---|---|---|
| Secret scanning | GitLeaks (default and custom rules) | Git history | A secret pattern matches |
| SAST | SonarQube (SonarCloud) | Backend code | The quality gate fails |
| SCA | OWASP Dependency-Check | Backend dependencies | A vulnerability has CVSS ≥ 7 |
| Container scanning | Trivy | Backend image | A Medium, High or Critical vulnerability is found |
| IaC scanning | Checkov | Terraform, Dockerfiles, Kubernetes | A policy check fails |
| DAST | OWASP ZAP baseline scan | Running backend endpoints | ZAP reports an alert |

Job reports are uploaded as workflow artifacts and are subject to GitHub's retention period.

## Project Contributions

Author's work, as recorded in this repository (the commit history has a single contributor account):

- AWS infrastructure described with Terraform.
- GitHub Actions pipeline integrating the six security controls.
- Introduction of test weaknesses in the application and infrastructure code.

Third-party security tools, actions and frameworks are the work of their respective projects. The frontend was initialized with Create React App.

## Validation and Results

- Latest run on `main` at the time of writing (commit `a45dea9`, 18 June 2026): all six control jobs and the summary job ended in failure.
- Detailed reports from that run are no longer retained, so individual failures are not attributed to specific findings here.
- No detection rate, performance figure or remediation result is claimed.

## Limitations

- A failing run does not block merging: `main` has no branch protection, and there is no deployment stage to stop.
- The ZAP job uses the baseline scan, which is passive; it is not an active penetration test.
- SAST, SCA and container scanning cover the backend only.
- `actions` for Trivy and Checkov are referenced by a moving branch rather than a pinned version.
- `docker-compose.yml` refers to directories that do not exist (`demo-app`, `demo-frontend`).
- The repository root duplicates parts of `backend/` and `frontend/`; the pipeline uses `backend/`.
- `.gitignore` contains unresolved merge-conflict markers.
- Kubernetes manifests reference local image names and are not deployed by the pipeline.

## Academic Context

Carried out in 2025–2026 during the author's engineering studies in cybersecurity at ENSA Marrakech.

## Documentation

- [Pipeline definition](.github/workflows/devsecops-pipeline.yml)
- [Terraform code](infrastructure/)
- [Kubernetes manifests](kubernetes/)
- [GitLeaks configuration](.gitleaks.toml)
- [Workflow runs](https://github.com/bachirsoukaina/devsecops-pipeline/actions)
