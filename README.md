# Containerized React + Vite App for AWS CodePipeline & ECR

A React + Vite frontend containerized with a multi-stage Docker + Nginx build and configured for automated Amazon ECR image builds via AWS CodeBuild (`buildspec.yml`).

## Pipeline Flow

```mermaid
flowchart LR
    Code[React + Vite Source] --> Build[CodeBuild: buildspec.yml]
    Build --> Docker[Multi-Stage Docker Build: node:22-alpine -> nginx:1.17.1-alpine]
    Docker --> ECR[Push Image to Amazon ECR]
    ECR --> Artifact[Generate imagedefinitions.json]
```

## Key Features
- **Multi-Stage `Dockerfile`**: Builds static assets in `node:22-alpine` and serves them through lightweight `nginx:1.17.1-alpine` using a custom `nginx.conf`.
- **AWS CodeBuild Integration (`buildspec.yml`)**: Authenticates with Amazon ECR, builds and tags the Docker image, pushes to ECR, and outputs `imagedefinitions.json` for downstream deployment stages.
- **IAM Policy (`policy.json`)**: Included permission policy reference for pipeline execution.

## Repository Structure
```text
├── src/             # React application source
├── public/          # Static assets
├── Dockerfile       # Multi-stage Node -> Nginx container build
├── nginx.conf       # Production Nginx server configuration
├── buildspec.yml    # AWS CodeBuild -> Amazon ECR pipeline spec
├── policy.json      # IAM policy definition
└── package.json     # Vite + React dependencies
```

## Run Locally

```bash
# Development server
npm install
npm run dev

# Production container
docker build -t codepipeline-devops .
docker run -p 8080:80 codepipeline-devops
```
