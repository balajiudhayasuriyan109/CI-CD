# CI/CD Repository

This repository contains the **application code** and **CI/CD workflows** for deploying to AWS infrastructure.

**Note**: This is a separate repository from infrastructure code. Infrastructure should be deployed first using either the Terraform or CloudFormation repositories.

## Repository Structure

```
CI-CD/
├── app/                          # Application source code
│   ├── frontend/                 # Frontend application
│   │   ├── Dockerfile
│   │   └── index.html
│   └── backend/                  # Backend API
│       ├── Dockerfile
│       ├── app.py
│       └── requirements.txt
└── .github/
    └── workflows/
        └── deploy.yml                 # Application deployment workflow
```

## Overview

This repository is separate from the infrastructure repositories and focuses on:
- **Application code**: Frontend and backend source code
- **CI/CD pipelines**: GitHub Actions workflows for building Docker images and deploying to ECS
- **Build artifacts**: Docker images built and pushed to ECR

## Workflow

### Deploy Application
**File**: `.github/workflows/deploy.yml`

- Builds Docker images from `app/` folder
- Pushes images to ECR repositories
- Updates ECS services (assumes infrastructure is already deployed)
- Works with either Terraform or CloudFormation infrastructure
- Uses GitHub Secrets for configuration

## GitHub Secrets Required

Configure these secrets in your GitHub repository settings:

- `AWS_ACCESS_KEY_ID`: AWS access key
- `AWS_SECRET_ACCESS_KEY`: AWS secret key
- `AWS_REGION`: AWS region (e.g., `us-east-1`)
- `ECR_REGISTRY`: ECR registry URL (e.g., `123456789012.dkr.ecr.us-east-1.amazonaws.com`)
- `PROJECT_NAME`: Project name (e.g., `testapp`)


## Usage

### Deployment Workflow

1. **Deploy Infrastructure First** (one-time or when infrastructure changes):
   - Use the **Terraform** repository (`IAC/Terraform/`) to deploy infrastructure with `terraform apply`
   - OR use the **CloudFormation** repository (`IAC/Cloud Formation/`) to deploy infrastructure

2. **Deploy Application** (automatic on code push):
   - Push code to `main` branch
   - Workflow automatically triggers on changes to `app/` folder
   - Docker images are built and pushed to ECR
   - ECS services are updated with new images

### Manual Deployment

You can also trigger the workflow manually:
- Go to **Actions** tab in GitHub
- Select the workflow (`Deploy Application`)
- Click **Run workflow**

## Development

### Local Development

1. Navigate to `app/frontend` or `app/backend`
2. Make code changes
3. Test locally
4. Commit and push to trigger CI/CD pipeline

### Docker Build (Local Testing)

```bash
# Frontend
cd app/frontend
docker build -t frontend:local .

# Backend
cd app/backend
docker build -t backend:local .
```

## Related Repositories

- **Infrastructure - Terraform**: `IAC/Terraform/` (Infrastructure as Code using Terraform)
- **Infrastructure - CloudFormation**: `IAC/Cloud Formation/` (Infrastructure as Code using CloudFormation)

## Notes

- Infrastructure must be deployed **before** running application deployment workflows
- This repository does **not** contain infrastructure code
- Application code is independent of the infrastructure tool (Terraform or CloudFormation)
- Same application code can be deployed to either infrastructure setup
