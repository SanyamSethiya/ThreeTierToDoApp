# Three Tier Todo App

## Overview

This repository contains a **Three Tier Todo Application** built with **React.js, Node.js, Express.js, MongoDB, Docker, Kubernetes, and AWS EKS**.

The goal of this project is to demonstrate how to containerize a full-stack application, store Docker images in **Amazon ECR**, deploy the application on **Amazon EKS**, and expose it to the internet using an **NGINX Ingress Controller** and an **AWS Load Balancer**.

The application consists of three layers:

* **Frontend** – React.js
* **Backend** – Node.js & Express.js
* **Database** – MongoDB

---

# Project Structure

```text
.
├── Application-Code/
├── Kubernetes-Manifests-Files/
└── README.md
```

---

# Architecture

```
User
   │
   ▼
AWS Load Balancer
   │
   ▼
NGINX Ingress Controller
   │
   ├──────────────┐
   ▼              ▼
Frontend      Backend
                   │
                   ▼
               MongoDB
```

---

# Tech Stack

### Frontend

* React.js

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### DevOps

* Docker
* Amazon ECR
* Amazon EKS
* Kubernetes
* NGINX Ingress Controller
* AWS Load Balancer
* AWS CLI
* kubectl
* eksctl

---

# Prerequisites

Before getting started, make sure you have:

* AWS Account
* Docker
* kubectl
* AWS CLI
* eksctl
* An IAM User with appropriate AWS permissions

---

# Deployment Workflow

1. Configure AWS CLI
2. Build Docker Images
3. Push Images to Amazon ECR
4. Create an Amazon EKS Cluster
5. Deploy Kubernetes Manifests
6. Install the NGINX Ingress Controller
7. Expose the application using an AWS Load Balancer

---

# Step 1 - Configure AWS CLI

Generate an Access Key and Secret Key for your IAM user and configure AWS CLI.

```bash
aws configure
```

---

# Step 2 - Build Docker Images

Frontend

```bash
docker build -t frontend .
```

Backend

```bash
docker build -t backend .
```

---

# Step 3 - Push Images to Amazon ECR

Authenticate Docker with Amazon ECR.

```bash
aws ecr get-login-password --region <region> \
| docker login \
--username AWS \
--password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com
```

Tag the images.

```bash
docker tag frontend:latest <ECR_FRONTEND_URI>:latest

docker tag backend:latest <ECR_BACKEND_URI>:latest
```

Push the images.

```bash
docker push <ECR_FRONTEND_URI>:latest

docker push <ECR_BACKEND_URI>:latest
```

---

# Step 4 - Create an Amazon EKS Cluster

```bash
eksctl create cluster \
--name three-tier-cluster \
--region us-west-2 \
--nodes 2
```

Update kubeconfig.

```bash
aws eks update-kubeconfig \
--region us-west-2 \
--name three-tier-cluster
```

Verify the cluster.

```bash
kubectl get nodes
```

---

# Step 5 - Deploy the Application

Deploy all Kubernetes manifests.

```bash
kubectl apply -f Kubernetes-Manifests-Files/
```

Verify the resources.

```bash
kubectl get all
```

---

# Step 6 - Install NGINX Ingress Controller

Install the Ingress Controller.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/aws/deploy.yaml
```

Verify the installation.

```bash
kubectl get pods -n ingress-nginx
```

---

# Step 7 - Access the Application

Apply the Ingress resource.

```bash
kubectl apply -f ingress.yaml
```

Check the Load Balancer.

```bash
kubectl get ingress
```

Once the AWS Load Balancer is provisioned, copy its DNS name and open it in your browser to access the application.

---

# Kubernetes Resources

The project includes Kubernetes manifests for:

* Namespace
* Deployments
* Services
* MongoDB
* Configurations
* Persistent Storage
* Ingress

---

# Cleanup

Delete the EKS Cluster.

```bash
eksctl delete cluster \
--name three-tier-cluster \
--region us-west-2
```

To avoid AWS charges, also delete any remaining:

* Load Balancers
* ECR Repositories (optional)
* Security Groups (if unused)
* EBS Volumes (if created)

---

# Learning Objectives

This project demonstrates:

* Building a Three Tier Application
* Dockerizing Frontend and Backend
* Managing Docker Images with Amazon ECR
* Deploying Applications on Amazon EKS
* Kubernetes Deployments and Services
* Exposing Applications with NGINX Ingress
* Using an AWS Load Balancer to provide external access

---

# License

This project is intended for learning and educational purposes.
