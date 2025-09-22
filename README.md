# Node.js CI/CD with GitHub Actions & Docker

## Overview
This is a sample Node.js app to demonstrate CI/CD using GitHub Actions and Docker.

## Workflow Steps
- Checkout code
- Install dependencies
- Run tests
- Build Docker image
- Push image to DockerHub

## Usage
- On any push to `main` branch, the workflow will execute
- Docker image will be pushed to DockerHub under `dockerhub_username/nodejs-demo-app:latest`

## Note
Make sure you've added secrets in GitHub:
- `DOCKER_USERNAME`
- `DOCKER_PASSWORD`
