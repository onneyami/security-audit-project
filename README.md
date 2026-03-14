# Kubernetes Security Audit with kube-bench and Trivy

This project demonstrates how to perform security audits on a Kubernetes cluster using **kube-bench** and integrate vulnerability scanning of container images with **Trivy** in CI/CD.

## Purpose

- Automate CIS benchmark checks on Kubernetes cluster using kube-bench.
- Regularly scan container images for vulnerabilities using Trivy.
- Integrate security into the development pipeline (DevSecOps).

## Technologies

- kube-bench
- Trivy
- Kubernetes (kind)
- GitHub Actions
- Docker
- Bash

## Prerequisites

- Docker, kind, kubectl installed.
- Git.

## Setup and Usage

### 1. Create a kind cluster

```bash
./scripts/create-cluster.sh
```

### 2. Run kube-bench manually

```
kubectl apply -f kube-bench/job.yaml
kubectl logs job/kube-bench
```

### 3. Schedule periodic kube-bench scans

```
kubectl apply -f kube-bench/cronjob.yaml
```

Check cronjobs:

```
kubectl get cronjobs
```

### 4. Test Trivy scan locally

```
docker build -t test-app trivy/
trivy image test-app
```

### 5. CI Integration

The GitHub Actions workflow (`.github/workflows/trivy-scan.yml`) automatically scans the Docker image on every push. To see it in action, push to your repository and check the Actions tab.
