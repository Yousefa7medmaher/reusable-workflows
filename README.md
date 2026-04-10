# 🚀 Reusable Workflows

This repository contains reusable GitHub Actions workflows to standardize CI/CD across multiple projects.
It is mainly designed to simplify deployments to **AWS EKS (Kubernetes)** using GitHub Actions.

---

## 📦 What's Inside

### 🔁 Reusable CD Workflow (EKS)

A generic deployment workflow that:

- Deploys Kubernetes manifests from `/k8s`
- Updates image tags dynamically
- Uses AWS EKS
- Verifies deployment rollout

---

## ⚙️ Features

| Feature | Status |
|---|---|
| Reusable workflows (`workflow_call`) | ✅ |
| AWS authentication (Access Key + Secret) | ✅ |
| Kubernetes deployments (`kubectl`) | ✅ |
| ECR image support | ✅ |
| Environment-based deployments (dev / staging / prod) | ✅ |
| Simple YAML-based configuration | ✅ |
| Helm required | ❌ |
| External GitOps dependency | ❌ |

---

## 🚀 How It Works

### 1. Build your Docker image (CI pipeline)

Push your image to Amazon ECR:

```
123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0.0
```

### 2. Call the reusable workflow

Example usage in another repo:

```yaml
jobs:
  deploy:
    uses: your-org/reusable-workflows/.github/workflows/cd-eks.yml@main
    with:
      image_tag: "1.0.0"
      cluster_name: "my-eks-cluster"
      namespace: "default"
      service_name: "my-service"
      repo_name: "my-repo"
    secrets:
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      AWS_ACCOUNT_ID: ${{ secrets.AWS_ACCOUNT_ID }}
```

---

## 📁 Expected Project Structure (Target Repo)

Your application repo should have:

```
k8s/
  deployment.yaml
  service.yaml
```

Inside `deployment.yaml`, use the following placeholder:

```yaml
image: IMAGE_PLACEHOLDER
```

> The workflow will replace it automatically with the correct ECR image.

---

## 🔐 Required Secrets

Each consuming repository must define the following secrets:

| Secret | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS access key for authentication |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key for authentication |
| `AWS_ACCOUNT_ID` | AWS account ID for ECR image path |

---

## 🌍 Required Inputs

| Input | Description |
|---|---|
| `image_tag` | Docker image tag |
| `cluster_name` | EKS cluster name |
| `namespace` | Kubernetes namespace |
| `service_name` | Deployment name |
| `repo_name` | ECR repository name |

---

## ⚠️ Notes

- This setup is designed for **simplicity and speed**
- It does **not** use Helm or GitOps tools
- Suitable for **small to medium** microservices architectures
- For advanced setups, consider [Helm](https://helm.sh/) or [ArgoCD](https://argo-cd.readthedocs.io/)

---

## 📌 Example Use Case

- Multiple microservices
- Same deployment pattern
- Centralized CD logic
- Faster onboarding for new services

---

## 🧠 Goal

Avoid rewriting CI/CD pipelines for every service by using a **single reusable deployment workflow**.

---

## 📄 License

[MIT](LICENSE)
