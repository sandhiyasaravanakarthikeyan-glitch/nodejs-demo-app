# Node.js Demo App: CI/CD Pipeline with GitHub Actions and Docker

## Overview

This project demonstrates an automated CI/CD pipeline for a Node.js application. Whenever code is pushed to the GitHub repository, GitHub Actions builds the application, creates a Docker image and publishes it to Docker Hub.

## Objectives

- Automate the build and image delivery process
- Containerize a Node.js application using Docker
- Publish a ready-to-run image to Docker Hub
- Understand the core concepts of CI/CD

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Application runtime |
| GitHub | Source code hosting and version control |
| GitHub Actions | CI/CD automation |
| Docker | Containerization |
| Docker Hub | Container image registry |

## CI/CD Workflow

```mermaid
flowchart LR
    A[Code Push] --> B[GitHub Actions Triggered]
    B --> C[Build Application]
    C --> D[Create Docker Image]
    D --> E[Push to Docker Hub]
```

1. The developer pushes code to the GitHub repository.
2. GitHub Actions automatically triggers the workflow.
3. The application is built.
4. A Docker image is created.
5. The image is pushed to Docker Hub.

## Docker Image

**Repository:** `santhiyasaravanakarthikeyan/nodejs-demo-app`

## Getting Started

### Prerequisites

- Docker installed and running
- Port 3000 available on your machine

### 1. Pull the image

```bash
docker pull santhiyasaravanakarthikeyan/nodejs-demo-app:latest
```

### 2. Run the container

```bash
docker run -d --name nodejs-demo -p 3000:3000 santhiyasaravanakarthikeyan/nodejs-demo-app:latest
```

### 3. Verify the container is running

```bash
docker ps
```

### 4. Access the application

Open <http://localhost:3000> in your browser.

### 5. Stop and remove the container

```bash
docker stop nodejs-demo
docker rm nodejs-demo
```

## Conclusion

This project shows how GitHub Actions and Docker can automate the path from a code push to a published, ready-to-run container image. It provides practical experience with the fundamentals of CI/CD automation.
