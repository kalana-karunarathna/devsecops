# Security Policy

## Supported Branches

Security updates are maintained for the following branch:

| Branch | Supported |
|--------|-----------|
| main   | Yes       |
| devops | Yes       |

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please do not create a public issue with sensitive details.

Instead, report it privately to the project maintainer.

Please include:
- A clear description of the vulnerability
- Steps to reproduce
- Affected component
- Possible impact
- Suggested mitigation, if available

## Security Practices Used

This project includes:
- GitHub Actions CI/CD security checks
- Gitleaks secret scanning
- Trivy container image scanning
- Checkov IaC scanning
- Hadolint Dockerfile scanning
- npm audit dependency scanning
- CodeQL static analysis
- Dependabot dependency monitoring
- Kubernetes NetworkPolicies
- Docker Compose secrets
- Restricted EKS API endpoint CIDR
