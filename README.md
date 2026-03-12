# Brain Tasks App — Production Deployment

##  Project Overview
This project deploys a React application (Brain Tasks App) to a production-ready state using Docker, AWS ECR, Kubernetes (EKS), CodeBuild, CodePipeline, and CloudWatch.

**GitHub Repository:** https://github.com/Rohan0107/Brain-task-app

**Live Application URL:** http://k8s-default-braintas-880bbf14cb-f37ee619adfee1fc.elb.ap-south-1.amazonaws.com

**Load Balancer ARN:** k8s-default-braintas-880bbf14cb-f37ee619adfee1fc.elb.ap-south-1.amazonaws.com

---

##  Tech Stack
- **Frontend:** React (Vite)
- **Containerization:** Docker + Nginx
- **Container Registry:** AWS ECR
- **Orchestration:** Kubernetes on AWS EKS
- **CI/CD:** AWS CodePipeline + CodeBuild
- **Monitoring:** AWS CloudWatch
- **Version Control:** GitHub

---

##  Project Structure
```
Brain-Tasks-App/
├── dist/                   # Built React app
├── Dockerfile              # Docker configuration
├── deployment.yaml         # Kubernetes deployment manifest
├── service.yaml            # Kubernetes service manifest
├── buildspec.yml           # CodeBuild build specification
└── README.md               # Project documentation
```

---

## Setup Instructions

### Prerequisites
- Docker installed
- AWS CLI configured
- kubectl installed
- eksctl installed
- AWS Account with appropriate permissions

### Step 1 — Clone the Repository
```bash
git clone https://github.com/Rohan0107/Brain-task-app.git
cd Brain-task-app
```

### Step 2 — Build Docker Image
```bash
docker build -t brain-tasks-app .
docker run -p 3000:80 brain-tasks-app
```
Visit http://localhost:3000 to verify the app is running.

### Step 3 — Push to AWS ECR
```bash
#Login to ECR
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 837133225005.dkr.ecr.ap-south-1.amazonaws.com

#Tag and push
docker tag brain-tasks-app:latest 837133225005.dkr.ecr.ap-south-1.amazonaws.com/brain-tasks-app:latest
docker push 837133225005.dkr.ecr.ap-south-1.amazonaws.com/brain-tasks-app:latest
```

# Step 4 — Deploy to EKS
```bash
#Connect to cluster
aws eks update-kubeconfig --name brain-tasks-cluster --region ap-south-1

#Deploy
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

#Verify
kubectl get pods
kubectl get svc
```

---

#CI/CD Pipeline Explanation

The pipeline automates the entire build and deployment process:

```
GitHub Push
    ↓
CodePipeline Triggered
    ↓
CodeBuild — Builds Docker image & pushes to ECR
    ↓
Deploy Stage — Applies deployment.yaml to EKS cluster
    ↓
App Updated on Kubernetes
```

#Pipeline Stages:
1. **Source** — Monitors GitHub repo for changes on `main` branch
2. **Build** — CodeBuild runs `buildspec.yml` to build and push Docker image to ECR
3. **Deploy** — CodePipeline applies Kubernetes manifests to EKS cluster using kubectl

#buildspec.yml Explanation:
- **pre_build** — Logs into AWS ECR
- **build** — Builds Docker image and tags it
- **post_build** — Pushes image to ECR repository

---

## ☸️ Kubernetes Configuration

#deployment.yaml
Defines how the app runs in Kubernetes:
- 1 replica of the app container
- Uses the ECR image
- Exposes port 80

#service.yaml
Exposes the app to the internet:
- Type: LoadBalancer
- Creates an AWS Load Balancer automatically
- Routes traffic from port 80 to the container

---

#Monitoring
CloudWatch is used to monitor:
- **Build logs** — `/aws/codebuild/brain-tasks-build`
- **EKS control plane logs** — API server, authenticator, scheduler
- **Application logs** — via kubectl logs

---

#Cleanup
To avoid AWS charges after the project:
```bash
# Delete Kubernetes resources
kubectl delete svc brain-tasks-service
kubectl delete deployment brain-tasks-app

# Delete EKS cluster
eksctl delete cluster --name brain-tasks-cluster --region ap-south-1
```

---

#Screenshots
Screenshots of each component are attached in the submission document.
