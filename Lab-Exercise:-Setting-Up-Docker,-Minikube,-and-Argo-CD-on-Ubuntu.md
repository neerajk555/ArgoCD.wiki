## Objective
In this lab, you will learn how to install and configure Docker, Minikube, and Argo CD on an Ubuntu system. These tools are essential for container orchestration and GitOps practices in modern DevOps environments.

## Prerequisites
- Ubuntu operating system (20.04 LTS or newer)
- Sudo privileges
- Terminal access
- Internet connection
- Minimum 4GB RAM
- 2 CPUs
- 20GB free disk space

## Estimated Time
60-90 minutes

## Part 1: Installing Docker
### Objective
Install Docker and configure it for non-root user access.

### Steps
1. Update the package index:
```bash
sudo apt update
```

2. Install required dependencies:
```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
```

3. Add Docker's official GPG key:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

4. Add Docker repository:
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

5. Update package index again:
```bash
sudo apt update
```

6. Install Docker:
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

7. Add your user to docker group:
```bash
sudo usermod -aG docker $USER
```

### Verification
Run the following command to verify Docker installation:
```bash
docker --version
```

Expected output should show the Docker version number.

## Part 2: Installing Minikube
### Objective
Install Minikube and kubectl to run a local Kubernetes cluster.

### Steps
1. Download the latest Minikube binary:
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

2. Install Minikube:
```bash
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

3. Install kubectl:
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

4. Start Minikube:
```bash
minikube start --driver=docker
```

### Verification
Run these commands to verify Minikube installation:
```bash
minikube version
kubectl version --client
minikube status
```

## Part 3: Installing Argo CD
### Objective
Install and configure Argo CD for GitOps practices.

### Steps
1. Create namespace for Argo CD:
```bash
kubectl create namespace argocd
```

2. Apply Argo CD installation manifest:
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

3. Wait for all pods to be ready:
```bash
kubectl wait --for=condition=Ready pods --all -n argocd
```

4. Get the Argo CD admin password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

5. Install Argo CD CLI:
```bash
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64
```

6. Set up port forwarding for Argo CD UI:
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### Verification
Run the following command to verify Argo CD installation:
```bash
kubectl get pods -n argocd
```

All pods should show 'Running' status.

## Accessing Argo CD
- URL: https://localhost:8080
- Username: admin
- Password: Retrieved from step 4 in Part 3

## Troubleshooting

### Common Issues and Solutions

1. Docker permission denied
```bash
# Solution: Log out and log back in, or run:
newgrp docker
```

2. Minikube fails to start
```bash
# Solution: Check system resources and try:
minikube delete
minikube start --driver=docker --memory=4096 --cpus=2
```

3. Argo CD UI not accessible
```bash
# Solution: Verify port forwarding and try:
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

## Clean Up
To clean up resources when done:
```bash
# Stop Minikube
minikube stop

# Delete Minikube cluster
minikube delete

# Remove Argo CD
kubectl delete namespace argocd
```

## Additional Notes
- Keep your admin password secure
- Log out and log back in after adding user to docker group
- For production environments, additional security configurations are recommended
- Regular updates are important for security

## Next Steps
1. Explore Docker container creation
2. Learn Kubernetes basics using Minikube
3. Set up a GitOps workflow with Argo CD
