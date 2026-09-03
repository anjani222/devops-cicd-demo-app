# Spring Boot CI/CD Pipeline with Jenkins, Docker and AWS EC2

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for a Spring Boot application using GitHub, Jenkins, Maven, Docker, Docker Hub, and AWS EC2.

The pipeline automatically builds, tests, packages, containerizes, publishes, and deploys the application whenever a code change is pushed to the GitHub repository.

The current implementation deploys the application as a Docker container on an AWS EC2 instance.

---

## CI/CD Architecture

```text
Developer
    |
    | git push
    v
GitHub Repository
    |
    | Webhook
    v
Jenkins
    |
    v
Maven Build & Test
    |
    v
JAR Package
    |
    v
Docker Image Build
    |
    v
Docker Hub
    |
    | Pull Latest Image
    v
AWS EC2
    |
    | Remove Previous Container
    | Run New Container
    v
Spring Boot Application
```

---

## Technologies Used

- Java
- Spring Boot
- Maven
- Git
- GitHub
- Jenkins
- Docker
- Docker Hub
- AWS EC2
- Linux / Ubuntu

---

## CI/CD Workflow

### 1. Source Code Management

Application source code and pipeline configuration are maintained in GitHub.

A developer pushes changes using Git:

```bash
git add .
git commit -m "your commit message"
git push origin main
```

### 2. GitHub Webhook

A GitHub webhook automatically notifies Jenkins whenever changes are pushed to the `main` branch.

This triggers the Jenkins pipeline without requiring a manual build.

### 3. Build and Test

Jenkins uses the Maven Wrapper to build and test the Spring Boot application.

```bash
./mvnw clean package
```

This performs the build, runs the tests, and creates the application JAR file.

### 4. Docker Image Build

After a successful Maven build, Jenkins builds a Docker image using the project's `Dockerfile`.

```bash
docker build -t devops-cicd-demo-app .
```

### 5. Push Image to Docker Hub

Jenkins authenticates with Docker Hub using credentials securely configured in Jenkins.

The Docker image is tagged and pushed to the Docker Hub repository:

```text
hianjanijha/devops-cicd-demo-app:latest
```

### 6. Automated Deployment

After publishing the image, the deployment stage:

1. Pulls the latest image from Docker Hub.
2. Stops/removes the previously deployed container if it exists.
3. Creates and starts a new container from the latest image.

The application is mapped as:

```text
EC2 Port 8081 -> Container Port 8080
```

---

## Jenkins Pipeline Stages

The current Jenkins pipeline contains the following stages:

```text
Build and Test
      |
      v
Build Docker Image
      |
      v
Push Docker Image
      |
      v
Deploy Application
```

Pipeline configuration is maintained as code in the:

```text
Jenkinsfile
```

---

## Application Endpoint

The Spring Boot application provides the following endpoint:

```text
GET /hello
```

Example response:

```text
Hello from DevOps CI/CD Pipeline - Webhook Test!
```

After deployment, the application can be accessed through the EC2 public IP on port `8081` when allowed by the EC2 Security Group.

Example:

```text
http://<EC2-PUBLIC-IP>:8081/hello
```

---

## Project Structure

```text
devops-cicd-demo-app/
|
|-- src/
|-- .mvn/
|-- Dockerfile
|-- Jenkinsfile
|-- pom.xml
|-- mvnw
|-- mvnw.cmd
|-- README.md
|-- .gitignore
`-- .gitattributes
```

---

## Current Project Status

### Implemented

- Spring Boot REST application
- Git and GitHub source control
- Maven build and automated testing
- JAR packaging
- Dockerfile
- Automated Docker image build
- Docker Hub integration
- Jenkins CI/CD pipeline
- GitHub webhook integration
- Automatic pipeline triggering on Git push
- Automated Docker image publishing
- Automated Docker image pull during deployment
- Automatic replacement of the previous container
- Automated deployment on AWS EC2
- External application access through EC2

### Current CI/CD Flow

```text
Git Push
   |
   v
GitHub
   |
   v
Webhook
   |
   v
Jenkins
   |
   v
Maven Build + Test
   |
   v
JAR
   |
   v
Docker Build
   |
   v
Docker Hub
   |
   v
Docker Pull
   |
   v
Container Replacement
   |
   v
Application Deployment on AWS EC2
```

---

## Planned Enhancements

The project will be progressively enhanced with:

- SonarQube code quality analysis
- Kubernetes container orchestration
- Kubernetes Deployments and Services
- Argo CD
- GitOps-based continuous delivery
- Improved deployment and rollback strategies
- Health checks and production-style deployment practices

These components are part of the project roadmap and are not part of the current implementation.

---

## Learning Objective

The objective of this project is to build a practical understanding of an end-to-end DevOps CI/CD lifecycle by progressively evolving a Spring Boot application from source code to an automated deployment workflow.

The project will continue to evolve toward a Kubernetes and GitOps-based deployment architecture.