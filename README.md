# Final Project – Node.js Deployment with Docker, Jenkins, and Kubernetes

## Overview

This project demonstrates a basic CI/CD workflow for a Node.js application. The application is packaged into a Docker image, and a Jenkins pipeline builds and runs the image before applying Kubernetes deployment and service manifests.

## Technology Stack

- **Node.js** – application runtime
- **Express.js** – HTTP web framework
- **Docker** – application containerization
- **Jenkins** – CI/CD pipeline automation
- **Kubernetes** – deployment and service orchestration

## Project Structure

```text
.
├── index.js       # Express application
├── dockerfile     # Docker image instructions
├── pipeline       # Jenkins declarative pipeline
└── nodejs.yml     # Kubernetes Deployment and Service
```

## Application

The Express application listens on port **3000** and responds to requests at the root endpoint:

```text
GET /
```

Expected response:

```text
Hello from Docker 🚀
```

## Run Locally

1. Install Node.js and npm.
2. Install the project dependencies (Express must be listed in `package.json`):

   ```bash
   npm install
   ```

3. Start the application:

   ```bash
   node index.js
   ```

4. Open `http://localhost:3000` in your browser.

## Build and Run with Docker

Build the image from the repository root:

```bash
docker build -f dockerfile -t dockernode .
```

Run the container and publish its application port:

```bash
docker run -d --name nodejs -p 3000:3000 dockernode
```

Check the running container:

```bash
docker ps
docker logs nodejs
```

Open `http://localhost:3000` to test the application.

## Jenkins CI/CD Pipeline

The `pipeline` file defines these stages:

1. **Checkout repository** – checks out the `main` branch from GitHub.
2. **Docker image build** – builds the `dockernode` image using the Dockerfile.
3. **Docker container run** – starts a container from the image.
4. **Kubernetes deployment** – applies `nodejs.yml` and displays the pods, deployment, and service.

The Jenkins agent needs the required Docker and Kubernetes command-line tools, permission to access the Docker daemon, and a configured Kubernetes context with deployment permissions.

## Kubernetes Deployment

The `nodejs.yml` manifest defines:

- A Deployment named `node` with **2 replicas**.
- A container listening on port **3000**.
- An image pull secret named `mysecret`.
- A NodePort Service named `my-service`, exposing port **80** and targeting container port **3000** on NodePort **30065**.

Apply the manifest manually when needed:

```bash
kubectl apply -f nodejs.yml
```

Verify the resources:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

To access the application through the NodePort, use:

```text
http://<KUBERNETES-NODE-IP>:30065
```

Ensure that the node port is reachable through your network and firewall.

## Prerequisites and Configuration Notes

Before running the full pipeline, check the following:

- The repository must contain a valid `package.json` with Express listed as a dependency. The current repository file listing does not show a `package.json`; add and commit it before building the Docker image.
- The Kubernetes image reference in `nodejs.yml` must point to an image available in your container registry. Update `yekqpapp4q/nodejs` if you publish the image under a different name.
- Create the Kubernetes image pull secret named `mysecret` if the registry requires authentication, or remove `imagePullSecrets` for a public image.
- Make sure the Jenkins agent has access to the target Kubernetes cluster.
- The pipeline currently starts a container named `nodejs`. Remove an existing container with that name before rerunning the stage, or update the pipeline to handle repeated runs.

## Author

**Mihras Salim**

---

This repository is a learning project demonstrating the flow from application code to Docker, Jenkins CI/CD, and Kubernetes deployment.
