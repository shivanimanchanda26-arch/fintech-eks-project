# FinVault - Secure Cloud-Native Application on AWS EKS
CS581 Signature Project

## Architecture
- AWS EKS cluster (fintech-cluster, us-east-1)
- 3-tier app: Frontend (nginx) + Backend (Node.js) + Database (PostgreSQL)
- VPC with public/private subnets

## Setup Steps
1. `aws eks update-kubeconfig --region us-east-1 --name fintech-cluster`
2. `kubectl create namespace fintech`
3. `kubectl apply -f db-deployment.yaml`
4. `kubectl apply -f backend-deployment.yaml`
5. `kubectl apply -f frontend-deployment.yaml`
6. `kubectl apply -f rbac.yaml`
7. `kubectl apply -f serviceaccount.yaml`
8. `kubectl apply -f np-backend.yaml`
9. `kubectl apply -f np-database.yaml`
10. `kubectl apply -f configmap.yaml`

## Security Controls
- RBAC: developer (read-only) and admin roles
- Network Policies: default-deny-all, tiered access
- Secrets: TLS cert, DB credentials, app secrets
- Image scanning: Trivy (nginx=0 CVEs, postgres=HIGH CVEs documented)
- CloudWatch logging enabled on all control plane components
- Pod Security Standards: baseline enforced on fintech namespace
