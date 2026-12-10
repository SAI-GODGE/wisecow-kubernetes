# Wisecow – Dockerized Kubernetes Application with HTTPS

## Project Overview

This project demonstrates how to containerize the Wisecow application using Docker, deploy it on Kubernetes, automate Docker image builds using GitHub Actions, and enable secure HTTPS communication using NGINX Ingress and TLS.

## Technologies Used

- Docker
- Kubernetes
- Minikube
- NGINX Ingress Controller
- GitHub Actions
- Docker Hub
- TLS / HTTPS
- AWS EC2
- Ubuntu Linux

## Architecture

The application follows this request flow:

```text
User Browser
     |
     | HTTPS (443)
     v
AWS EC2 Instance
     |
     v
NGINX Ingress Controller
     |
     v
Kubernetes Service
     |
     v
Wisecow Deployment
     |
     v
Wisecow Container (4499)
```

GitHub Actions automates Docker image building and publishing to Docker Hub whenever changes are pushed to the `main` branch.

## Project Structure

```text
wisecow/
├── .github/
│   └── workflows/
│       └── ci-cd.yaml
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── Dockerfile
├── wisecow.sh
├── .gitignore
├── LICENSE
└── README.md
```

## 1. Docker Image Creation

The Dockerfile uses Ubuntu 24.04 as its base image and installs the required packages:

- Bash
- Fortune
- Cowsay
- Netcat

Build the Docker image:

```bash
docker build -t wisecow:v1 .
```

Run the container:

```bash
docker run -d -p 4499:4499 --name wisecow wisecow:v1
```

Access the application:

```text
http://localhost:4499
```

## 2. Kubernetes Deployment

This project uses Minikube as the Kubernetes environment.

Enable Minikube's Docker environment and build the image:

```bash
eval $(minikube docker-env)
docker build -t wisecow:v1 .
```

Apply the Kubernetes Deployment and Service:

```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
```

Check the resources:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

The application container listens on port `4499`, and the Kubernetes NodePort Service exposes it on port `30080`.

## 3. GitHub Actions CI Pipeline

GitHub Actions automates the Docker image build and push process.

The workflow is located at:

```text
.github/workflows/ci-cd.yaml
```

Whenever code is pushed to the `main` branch, the workflow:

1. Checks out the repository.
2. Sets up Docker Buildx.
3. Logs in to Docker Hub.
4. Builds the Docker image.
5. Pushes the image to Docker Hub.

The workflow publishes two image tags:

```text
sai4518/wisecow:latest
sai4518/wisecow:<commit-sha>
```

### GitHub Secrets

The following repository secrets are configured for Docker Hub authentication:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

The workflow can also be started manually using the GitHub Actions interface.

## 4. HTTPS Configuration Using TLS

To enable secure communication, the project uses the NGINX Ingress Controller and a Kubernetes TLS Secret.

Enable the Ingress addon:

```bash
minikube addons enable ingress
```

Generate a self-signed TLS certificate:

```bash
mkdir -p tls

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls/tls.key \
  -out tls/tls.crt \
  -subj "/CN=wisecow.local" \
  -addext "subjectAltName=DNS:wisecow.local"
```

Create the Kubernetes TLS Secret:

```bash
kubectl create secret tls wisecow-tls \
  --cert=tls/tls.crt \
  --key=tls/tls.key
```

Apply the Ingress configuration:

```bash
kubectl apply -f kubernetes/ingress.yaml
```

Check the Ingress:

```bash
kubectl get ingress
```

The Ingress routes HTTPS traffic for `wisecow.local` to the `wisecow-service` on port `4499`.

## 5. Accessing the Application

For local browser access, add the following entry to the client's hosts file, replacing the IP with the public IP of your EC2 instance:

```text
<EC2-PUBLIC-IP> wisecow.local
```

For the EC2 Minikube setup, HTTPS traffic is forwarded from EC2 port `443` to the NGINX Ingress HTTPS NodePort `31072`.

Open the application:

```text
https://wisecow.local
```

The project uses a self-signed certificate, so browsers may display a certificate security warning.

## 6. Verification Commands

Check the Kubernetes resources:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get ingress
kubectl get secrets
```

Check the application through HTTPS:

```bash
curl -k https://wisecow.local
```

A successful response returns the Wisecow fortune output.

## Important Notes

- The TLS private key and certificate files are excluded from Git using `.gitignore`.
- The GitHub Actions workflow automates Docker image building and publishing. Updating the running Kubernetes Deployment with each new image is not automated in the current implementation.
- The demonstration environment uses Minikube and an EC2 instance.
- The self-signed certificate is intended for project demonstration and is not a trusted public certificate.

## Project Repository

GitHub: https://github.com/SAI-GODGE/wisecow-kubernetes

Docker Hub: https://hub.docker.com/r/sai4518/wisecow
