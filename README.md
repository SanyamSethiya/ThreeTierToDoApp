# Three Tier Todo App

## Overview

This repository contains a **Three Tier Todo Application** built using **React.js, Node.js, Express.js, MongoDB, Docker, Kubernetes, and Amazon EKS**.

The project demonstrates how to containerize a full-stack application, push Docker images to **Amazon ECR**, deploy them on **Amazon EKS**, and expose the application using the **NGINX Ingress Controller** and **AWS Load Balancer Controller**.

---

## Prerequisites

* Basic knowledge of Docker and AWS services.
* An AWS account with the necessary permissions.

---

## Project Structure

* Application Code
* Kubernetes Manifests Files
* Project Details

---

## Application Code

The `Application-Code` directory contains the source code for the Three Tier Todo Application. Explore this directory to understand the frontend and backend implementation.

---

## Kubernetes Manifests Files

The `Kubernetes-Manifests-Files` directory contains all Kubernetes manifest files required to deploy the application on Amazon EKS. These manifests include Deployments, Services, Persistent Volumes, ConfigMaps, Secrets, and Ingress resources.

---

## Project Details

### 🛠️ Tools Used

* Docker
* Amazon ECR
* Amazon EKS
* Kubernetes
* kubectl
* eksctl
* AWS CLI
* NGINX Ingress Controller
* AWS Load Balancer Controller

### 🚀 High-Level Overview

* Configure an IAM User with the required permissions.
* Launch an Ubuntu EC2 instance.
* Build and containerize the frontend and backend applications.
* Push Docker images to Amazon ECR.
* Create an Amazon EKS Cluster.
* Deploy the application using Kubernetes manifests.
* Configure the NGINX Ingress Controller.
* Expose the application using the AWS Load Balancer Controller.

### 📈 Learning Outcomes

This project covers the complete deployment workflow of a Three Tier Todo Application, including Docker image creation, Amazon ECR integration, Kubernetes deployments, Amazon EKS cluster management, Ingress configuration, and external access using an AWS Load Balancer.

---

# Getting Started

## Step 1: IAM Configuration

* Create a user `eks-admin` with `AdministratorAccess`.
* Generate Security Credentials: **Access Key** and **Secret Access Key**.

---

## Step 2: EC2 Setup

* Launch an Ubuntu instance in your preferred AWS region (e.g. `us-west-2`).
* SSH into the instance from your local machine.

---

## Step 3: Install AWS CLI v2

```shell
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install -i /usr/local/aws-cli -b /usr/local/bin --update
aws configure
```

---

## Step 4: Install Docker

```shell
sudo apt-get update
sudo apt install docker.io
docker ps
sudo chown $USER /var/run/docker.sock
```

---

## Step 5: Install kubectl

```shell
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --short --client
```

---

## Step 6: Install eksctl

```shell
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

---

## Step 7: Setup EKS Cluster

```shell
eksctl create cluster --name three-tier-cluster --region us-west-2 --node-type t2.medium --nodes-min 2 --nodes-max 2
aws eks update-kubeconfig --region us-west-2 --name three-tier-cluster
kubectl get nodes
```

---

## Step 8: Run Kubernetes Manifests

```shell
kubectl create namespace three-tier
kubectl apply -f .
kubectl delete -f .
```

---

## Step 9: Install AWS Load Balancer Controller

```shell
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json
eksctl utils associate-iam-oidc-provider --region=us-west-2 --cluster=three-tier-cluster --approve
eksctl create iamserviceaccount --cluster=three-tier-cluster --namespace=kube-system --name=aws-load-balancer-controller --role-name AmazonEKSLoadBalancerControllerRole --attach-policy-arn=arn:aws:iam::<YOUR_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy --approve --region=us-west-2
```

> **Note:** Replace `<YOUR_ACCOUNT_ID>` with your AWS Account ID.

---

## Step 10: Deploy AWS Load Balancer Controller

```shell
sudo snap install helm --classic
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system --set clusterName=three-tier-cluster --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller
kubectl get deployment -n kube-system aws-load-balancer-controller
kubectl apply -f full_stack_lb.yaml
```

---

# Cleanup

To delete the EKS cluster:

```shell
eksctl delete cluster --name three-tier-cluster --region us-west-2
```

To avoid unnecessary AWS charges:

* Stop or terminate the EC2 instance.
* Delete the AWS Load Balancer.
* Delete unused Security Groups.
* Delete unused ECR repositories (optional).
* Delete any remaining EBS volumes created by the cluster.

---

# Support

If you encounter any issues or have suggestions for improvements, feel free to open an issue in this repository.

---

## ⭐ If you found this project helpful, consider giving it a star!

Happy Learning! 🚀
