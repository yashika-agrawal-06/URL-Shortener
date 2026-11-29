# URL Shortener — Cloud & DevOps Project

A containerized URL Shortener built with Node.js, Express and Redis, deployed on Amazon EKS. The project demonstrates containerization, Kubernetes orchestration, automated CI/CD using Jenkins, and CPU-based horizontal pod autoscaling.

## Architecture

```text
User
 |
 v
NGINX
 |
 v
Node.js / Express App
 |
 v
Redis
```

The application is containerized using Docker and deployed to Kubernetes on Amazon EKS.

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express
- **Database:** Redis
- **Containerization:** Docker, Docker Compose
- **Container Registry:** Docker Hub
- **Orchestration:** Kubernetes, Amazon EKS
- **Networking / Reverse Proxy:** NGINX
- **CI/CD:** Jenkins, GitHub
- **Autoscaling:** Kubernetes Horizontal Pod Autoscaler (HPA)
- **Testing:** Jest

## Features

- Shortens long URLs into short codes
- Redirects short URLs to their original destinations
- Stores URL mappings in Redis
- Provides REST API endpoints
- Implements request rate limiting
- Includes automated application tests
- Runs locally using Docker Compose
- Deploys automatically to Amazon EKS through Jenkins
- Scales application replicas based on CPU utilization

## CI/CD Pipeline

The Jenkins pipeline automates the deployment workflow:

1. Checks out the source code from GitHub
2. Installs dependencies and runs tests
3. Builds the Docker image
4. Pushes the image to Docker Hub
5. Verifies access to the EKS cluster
6. Updates the Kubernetes Deployment with the new image
7. Waits for the application rollout to complete

## Kubernetes & Autoscaling

The application runs in the `url-shortener` namespace on Amazon EKS.

Kubernetes components include:

- Node.js application Deployment
- Redis StatefulSet and persistent storage
- NGINX Deployment and Service
- Horizontal Pod Autoscaler

The HPA is configured with:

- Minimum replicas: 1
- Maximum replicas: 2
- CPU utilization target: 60%

During load testing, the application scaled from one replica to two when CPU utilization exceeded the target.

## Run Locally

### Using Docker Compose

```bash
docker compose up --build
```

### Run Tests

```bash
npm test
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/shorten` | Creates a shortened URL |
| GET | `/api/:code` | Redirects to the original URL |
| GET | `/health` | Application health check |

Example request:

```json
{
  "originalUrl": "https://example.com"
}
```

## Project Team

- **Yashika Agrawal:** AWS, EKS, Kubernetes, Jenkins CI/CD implementation and load testing
- **Vaibhav:** Docker, Docker Hub and HPA configuration
- **Shiva:** Assisted with CI/CD

## Learning Outcomes

- Containerizing applications with Docker
- Managing multi-container applications
- Deploying workloads on Amazon EKS
- Configuring Kubernetes Services and persistent storage
- Implementing CI/CD with Jenkins
- Automating image builds and deployments
- Testing CPU-based autoscaling with load testing
