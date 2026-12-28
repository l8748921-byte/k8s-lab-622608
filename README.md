Kubernetes + GitHub Lab

Roll Number: BSIT62S26S08

GitHub Username: l8748921-byte

Project Description

This project demonstrates how to deploy a simple website using Docker and Kubernetes.

Technologies Used

- Docker
- Kubernetes
- Kind
- GitHub
- GitHub Actions

Commands to Run the Project

docker build -t myweb:1.0 .
kind create cluster --name lab08
kind load docker-image myweb:1.0 --name lab08
kubectl apply -f k8s/
kubectl get nodes
kubectl get pods
kubectl port-forward service/web08 8080:80

How This Would Run in the Cloud

1. Push code to GitHub repository.
2. GitHub Actions automatically builds the Docker image.
3. A container registry stores the image.
4. A cloud Kubernetes cluster (Amazon EKS, Azure AKS, or Google GKE) pulls the image.
5. Kubernetes runs three copies of the application.
6. Users access the website.

Lab Work Completed

- Created a website and Docker image.
- Deployed the application on local Kubernetes.
- Scaled the deployment from 3 to 4 replicas.
- Tested Kubernetes self-healing by deleting a Pod.
- Created a GitHub Actions workflow.

Cloud Requirements: A cloud account and container registry are needed for a real cloud deployment.