# End-to-End DevSecOps CI/CD Pipeline

An automated DevSecOps pipeline built using GitHub Actions, Docker, AWS EC2, and multiple security tools. The project integrates code quality checks, automated testing, vulnerability scanning, container security, continuous deployment, and dynamic application security testing.

## Project Overview

This project demonstrates how to implement security throughout the software delivery lifecycle (Shift Left Security).

The pipeline automatically:
- Checks code quality.
- Scans repositories for exposed secrets.
- Checks application dependencies for vulnerabilities.
- Runs automated tests.
- Performs static code analysis using SonarQube.
- Builds and scans Docker images.
- Pushes Docker images to a container registry.
- Deploys the application to AWS EC2.
- Performs DAST using OWASP ZAP.

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions CI Pipeline
    |
    +--> Code Quality
    |
    +--> Secret Scanning (Gitleaks)
    |
    +--> Dependency Checks
    |
    +--> SonarQube Analysis
    |
    +--> Automated Tests
    |
    +--> Dockerfile Checks
    |
    v
Docker Image Build
    |
    v
Trivy Security Scan
    |
    v
Docker Hub / GHCR
    |
    v
AWS EC2 Deployment
(Self-hosted Runner)
    |
    v
OWASP ZAP DAST Scan
    |
    v
Application Deployed
```

## Technologies Used

| Category | Tools |
|---|---|
| CI/CD | GitHub Actions |
| Containerization | Docker, Docker Compose |
| Cloud | AWS EC2 |
| Code Quality | SonarQube |
| Secret Scanning | Gitleaks |
| Vulnerability Scanning | Trivy |
| Dockerfile Linting | Hadolint |
| DAST | OWASP ZAP |
| Version Control | Git, GitHub |
| Runner | GitHub Self-hosted Runner |

## Pipeline Stages

### 1. Code Quality
- Performs code quality checks.
- Runs application tests.
- Uses SonarQube for static code analysis.

### 2. Security Scanning
- Gitleaks detects exposed secrets.
- Dependency checks identify vulnerable packages.
- Trivy scans Docker images for vulnerabilities.
- Hadolint checks Dockerfile best practices.

### 3. Docker Build and Push
- Builds Docker images.
- Scans images before publishing.
- Pushes images to the configured container registry.

### 4. Continuous Deployment
- Uses an AWS EC2 self-hosted GitHub Actions runner.
- Pulls the latest Docker images.
- Deploys the application using Docker Compose.

### 5. Dynamic Application Security Testing
- Uses OWASP ZAP Baseline Scan.
- Scans the deployed application for potential web vulnerabilities.

## Key Features

- Automated CI/CD pipeline.
- Reusable GitHub Actions workflows.
- Matrix builds.
- Self-hosted runner on AWS EC2.
- Automated Docker image security scanning.
- Static and dynamic application security testing.
- Secure handling of GitHub Actions secrets.

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       ├── devsecops.yml
│       ├── code-quality.yml
│       ├── docker-checks.yml
│       └── dast.yml
├── frontend/
├── backend/
├── docker-compose.yml
├── README.md
└── ...
```

*Update the repository structure above to match your actual files.*

## Setup and Configuration

1. Clone the repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd <YOUR_PROJECT_DIRECTORY>
   ```

2. Configure the required GitHub Actions secrets.

3. Configure Docker Hub or GHCR credentials.

4. Configure the AWS EC2 self-hosted runner.

5. Configure SonarQube and its authentication token.

6. Ensure the application is accessible for the OWASP ZAP scan.

7. Push your changes to GitHub to trigger the workflow.

## Security Practices

- Never hardcode credentials or sensitive information.
- Use GitHub Secrets for authentication.
- Scan Docker images before deployment.
- Perform dependency and secret scanning.
- Integrate security checks into the CI/CD pipeline.

## Learning Outcomes

- Practical experience with GitHub Actions.
- Implementing CI/CD automation.
- Working with AWS EC2 self-hosted runners.
- Docker image building and deployment.
- Integrating DevSecOps security tools.
- Understanding SAST, DAST, and vulnerability scanning.
- Troubleshooting real-world CI/CD pipeline failures.

## Author

**Mohammad Talib**

GitHub: https://github.com/talibb09
