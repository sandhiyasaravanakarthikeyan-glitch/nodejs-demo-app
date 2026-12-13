# Task 1: Automate Code Deployment Using CI/CD Pipeline

## Project Overview
This project demonstrates the implementation of a Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions, Node.js, and Docker.

The main objective is to automate the application build and deployment process, reducing manual effort and improving deployment efficiency.

## Objectives
- Understand the CI/CD process.
- Automate application builds using GitHub Actions.
- Build Docker images for the Node.js application.
- Push Docker images to DockerHub.
- Run the application using Docker containers.

## Technologies Used
- **Node.js** – Backend application runtime.
- **GitHub** – Source code management.
- **GitHub Actions** – CI/CD workflow automation.
- **Docker** – Application containerization.
- **DockerHub** – Docker image repository.

## CI/CD Pipeline Workflow

1. Source code is maintained in a GitHub repository.
2. When code is pushed to the `main` branch, GitHub Actions automatically triggers the workflow.
3. The workflow executes the configured build process.
4. A Docker image is created for the application.
5. The Docker image is pushed to DockerHub.
6. The image is pulled and executed as a Docker container.

## DockerHub Repository

**Image Name:** `santhiyasaravanakarthikeyan/nodejs-demo-app`

## Steps to Run the Application Locally

**1. Pull the Docker image**

```bash
docker pull santhiyasaravanakarthikeyan/nodejs-demo-app:latest
```

**2. Run the Docker container**

```bash
docker run -d --name nodejs-demo -p 3000:3000 santhiyasaravanakarthikeyan/nodejs-demo-app:latest
```

**3. Check the running container**

```bash
docker ps
```

**4. Access the application**

Open the browser and visit:

`http://localhost:3000`

## Outcome

- Successfully configured a GitHub Actions CI/CD workflow.
- Automated the application build process.
- Created and pushed a Docker image to DockerHub.
- Successfully pulled and ran the Docker image locally.

## Conclusion

This internship task provided practical knowledge of CI/CD pipeline implementation using GitHub Actions and Docker. It helped in understanding automated builds, Docker image management, and application deployment.
