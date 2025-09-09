This exercise will guide you through deploying a simple Python Flask web application using Argo CD, demonstrating GitOps principles and continuous delivery practices.

## System Setup for Ubuntu

1. Update system packages:
   ```bash
   sudo apt update
   ```
   **Explanation**: Ensures your system has the latest package information and updates.

2. Install required system packages:
   ```bash
   sudo apt install -y curl git docker.io python3 python3-pip
   ```
   **Explanation**: Installs basic required tools for development and containerization.

3. Setup Docker permissions:
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```
   **Explanation**: Adds your user to the docker group to run Docker commands without sudo. You'll need to log out and back in for this to take full effect.

4. Install kubectl:
   ```bash
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
   ```
   **Explanation**: Installs kubectl CLI tool for managing Kubernetes clusters.

5. Install Minikube:
   ```bash
   curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
   sudo install minikube-linux-amd64 /usr/local/bin/minikube
   ```
   **Explanation**: Installs Minikube for local Kubernetes development.

6. Create development workspace:
   ```bash
   mkdir -p ~/projects/argocd-demo
   cd ~/projects/argocd-demo
   ```
   **Explanation**: Creates a dedicated directory for the project in your home directory.
   - The `-p` flag creates parent directories if they don't exist
   - Using `~/projects` follows common Linux organization practices

## Prerequisites
Before starting this exercise, ensure you have the following tools installed:
- Kubernetes cluster (Minikube or kind)
- kubectl CLI
- Git
- Docker
- Argo CD CLI

## Exercise Overview
You'll create a simple Flask web application, containerize it, and deploy it to Kubernetes using Argo CD. This exercise demonstrates:
- Creating a containerized Python web application
- Setting up Kubernetes manifests
- Implementing GitOps with Argo CD
- Managing application updates
- Testing self-healing capabilities

## Detailed Steps

### Step 1: Environment Setup
**Objective**: Set up your local development environment and Kubernetes cluster.

1. Set up project directory structure:
   ```bash
   cd ~/projects/argocd-demo
   mkdir -p {app,k8s-manifests,scripts}
   tree
   ```
   **Explanation**: 
   - Creates an organized project structure
   - `app/`: Contains application source code
   - `k8s-manifests/`: Contains Kubernetes configuration files
   - `scripts/`: Contains helper scripts
   - `tree` command shows the directory structure (install with `sudo apt install tree` if needed)

2. Configure Git global settings:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```
   **Explanation**: Sets up Git identity for commits. Required for proper version control.

3. Start your Kubernetes cluster:
   ```bash
   minikube start
   ```
   **Explanation**: This creates a local Kubernetes cluster where we'll deploy our application. Minikube provides a lightweight Kubernetes environment perfect for development and testing.

2. Install Argo CD:
   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```
   **Explanation**: This creates a dedicated namespace for Argo CD and installs all necessary components. Argo CD runs as a Kubernetes application itself.

3. Access Argo CD UI:
   ```bash
   kubectl port-forward svc/argocd-server -n argocd 8080:443
   ```
   **Explanation**: This command forwards Argo CD's web interface to your local machine, making it accessible at https://localhost:8080.

4. Get initial admin password:
   ```bash
   kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
   ```
   **Explanation**: Retrieves the auto-generated admin password needed for first-time login to Argo CD.

### Step 2: Application Development
**Objective**: Create a simple Python web application that we'll deploy using Argo CD.

1. Set up Python virtual environment:
   ```bash
   cd ~/projects/argocd-demo/app
   python3 -m venv venv
   source venv/bin/activate
   pip install --upgrade pip
   ```
   **Explanation**:
   - Creates an isolated Python environment for the project
   - Activates the virtual environment
   - Updates pip to the latest version
   - Note: Always use virtual environments to avoid package conflicts

2. Initialize Git repository:
   ```bash
   cd ~/projects/argocd-demo
   git init
   echo "venv/" >> .gitignore
   echo "__pycache__/" >> .gitignore
   ```
   **Explanation**:
   - Initializes Git repository in the project root
   - Creates .gitignore to exclude virtual environment and Python cache files
   **Explanation**: Sets up a new directory for our project and initializes Git for version control.

2. Create the Flask application (`app.py`):
   ```python
   from flask import Flask
   import os

   app = Flask(__name__)

   @app.route('/')
   def hello():
       return "Hello from Argo CD Demo App! Version: 1.0"

   if __name__ == '__main__':
       port = int(os.environ.get("PORT", 5000))
       app.run(host='0.0.0.0', port=port)
   ```
   **Explanation**: 
   - Creates a basic Flask web server
   - Defines a single route that returns a versioned message
   - Configures the server to listen on all interfaces
   - Uses environment variables for port configuration

3. Create `requirements.txt`:
   ```
   flask==2.0.1
   gunicorn==20.1.0
   ```
   **Explanation**:
   - Flask: Lightweight web framework for Python
   - Gunicorn: Production-grade WSGI HTTP Server
   These are the minimum dependencies needed for a production-ready Python web application.

4. Create `Dockerfile`:
   ```dockerfile
   FROM python:3.9-slim

   WORKDIR /app

   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt

   COPY . .

   EXPOSE 5000

   CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
   ```
   **Explanation**:
   - Uses lightweight Python base image
   - Sets up working directory
   - Installs dependencies first (better layer caching)
   - Copies application code
   - Exposes port 5000
   - Uses Gunicorn for production-grade serving

### Step 3: Kubernetes Configuration
**Objective**: Create the necessary Kubernetes manifests for deployment.

1. Set up Kubernetes manifests:
   ```bash
   cd ~/projects/argocd-demo/k8s-manifests
   mkdir -p {base,overlays}/{dev,prod}
   ```
   **Explanation**:
   - Creates a Kustomize-compatible directory structure
   - `base/`: Contains the common Kubernetes configurations
   - `overlays/`: Contains environment-specific configurations
   - `dev/` and `prod/`: Separate configurations for development and production

2. Set correct permissions:
   ```bash
   chmod 755 ~/projects/argocd-demo/k8s-manifests
   ```
   **Explanation**: Ensures the manifests directory is readable and executable but write-protected
   **Explanation**: Organizes Kubernetes configuration files in a dedicated directory.

2. Create deployment manifest (`k8s-manifests/deployment.yaml`):
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: flask-app
     labels:
       app: flask-app
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: flask-app
     template:
       metadata:
         labels:
           app: flask-app
       spec:
         containers:
         - name: flask-app
           image: your-registry/flask-app:1.0
           ports:
           - containerPort: 5000
           resources:
             limits:
               memory: "128Mi"
               cpu: "500m"
             requests:
               memory: "64Mi"
               cpu: "250m"
   ```
   **Explanation**:
   - Creates a deployment with 2 replicas for high availability
   - Sets resource limits to prevent container from consuming too many resources
   - Defines container port and image details
   - Uses labels for service discovery

3. Create service manifest (`k8s-manifests/service.yaml`):
   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: flask-app-service
   spec:
     selector:
       app: flask-app
     ports:
     - port: 80
       targetPort: 5000
     type: LoadBalancer
   ```
   **Explanation**:
   - Creates a LoadBalancer service to expose the application
   - Maps port 80 to container port 5000
   - Uses selector to find pods with label 'app: flask-app'

### Step 4: Local GitOps Setup
**Objective**: Set up a local Git repository for Argo CD to use.

1. Create a bare Git repository:
   ```bash
   mkdir -p ~/git-server
   cd ~/git-server
   git init --bare flask-app.git
   ```
   **Explanation**: 
   - Creates a bare Git repository that will act as our source of truth
   - A bare repository is like a remote repository but hosted locally
   - The `--bare` flag creates a repository without a working directory

2. Initialize and commit your application code:
   ```bash
   cd ~/projects/argocd-demo
   git init
   git add .
   git commit -m "Initial application setup"
   git remote add origin ~/git-server/flask-app.git
   git push -u origin main
   ```
   **Explanation**:
   - Initializes a Git repository in your project directory
   - Adds all files to version control
   - Creates the first commit
   - Links to your local bare repository
   - Pushes code to your local Git server

2. Create Argo CD application manifest (`k8s-manifests/application.yaml`):
   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: flask-demo
     namespace: argocd
   spec:
     project: default
     source:
       repoURL: file:///git-server/flask-app.git
       targetRevision: main
       path: k8s-manifests
     destination:
       server: https://kubernetes.default.svc
       namespace: default
     syncPolicy:
       automated:
         prune: true
         selfHeal: true
       syncOptions:
         - CreateNamespace=true
   ```
   **Explanation**:
   - Uses `file:///git-server/flask-app.git` as the repository URL to use the local Git repository
   - The path is relative to where Argo CD runs in the container
   - We'll mount our local Git repository into the Argo CD container
   **Explanation**:
   - Defines the application in Argo CD
   - Specifies source repository and path
   - Enables automated sync for continuous deployment
   - Configures self-healing and pruning for GitOps automation

### Step 5: Deployment
**Objective**: Deploy and verify the application.

1. Build and push Docker image:
   ```bash
   docker build -t your-registry/flask-app:1.0 .
   docker push your-registry/flask-app:1.0
   ```
   **Explanation**: Creates and publishes the container image to your registry.

2. Mount the local Git repository to Argo CD:
   ```bash
   # Create a ConfigMap for git-server directory
   kubectl create configmap git-repo --from-file=/home/$USER/git-server -n argocd

   # Patch the argocd-repo-server deployment to mount the repository
   kubectl patch deployment argocd-repo-server -n argocd --patch '
   {
     "spec": {
       "template": {
         "spec": {
           "volumes": [
             {
               "name": "git-repo",
               "configMap": {
                 "name": "git-repo"
               }
             }
           ],
           "containers": [
             {
               "name": "argocd-repo-server",
               "volumeMounts": [
                 {
                   "name": "git-repo",
                   "mountPath": "/git-server"
                 }
               ]
             }
           ]
         }
       }
     }
   }'
   ```
   **Explanation**:
   - Creates a ConfigMap containing your Git repository
   - Mounts the repository into the Argo CD repo server
   - Makes the local repository accessible to Argo CD

3. Apply Argo CD application:
   ```bash
   kubectl apply -f k8s-manifests/application.yaml
   ```
   **Explanation**: Creates the Argo CD application, which will sync from your local Git repository.

### Step 6: Testing and Verification
**Objective**: Verify deployment and test GitOps features.

1. Create a helper script for testing (`~/projects/argocd-demo/scripts/test-deployment.sh`):
   ```bash
   #!/bin/bash
   
   echo "Checking deployment status..."
   kubectl get deployments -n default
   
   echo -e "\nChecking pod status..."
   kubectl get pods -n default
   
   echo -e "\nChecking service status..."
   kubectl get svc flask-app-service
   
   echo -e "\nChecking pod logs..."
   POD=$(kubectl get pods -l app=flask-app -o jsonpath="{.items[0].metadata.name}")
   kubectl logs $POD
   ```
   
2. Make the script executable:
   ```bash
   chmod +x ~/projects/argocd-demo/scripts/test-deployment.sh
   ```
   **Explanation**:
   - Creates a convenient script to check deployment status
   - Makes the script executable
   - Consolidates common debugging commands

1. Check application status:
   ```bash
   kubectl get svc flask-app-service
   ```
   **Explanation**: Gets the service IP to access your application.

2. Test self-healing:
   ```bash
   kubectl scale deployment flask-app --replicas=1
   ```
   **Explanation**: Manually scale down the deployment. Argo CD will detect this drift and restore it to 2 replicas.

3. Make an application change:
   ```bash
   # Update the version in app.py
   cd ~/projects/argocd-demo/app
   sed -i 's/Version: 1.0/Version: 2.0/' app.py
   
   # Build and tag new image
   docker build -t flask-app:2.0 .
   
   # Update deployment manifest
   cd ~/projects/argocd-demo/k8s-manifests
   sed -i 's/flask-app:1.0/flask-app:2.0/' deployment.yaml
   
   # Commit and push to local repository
   cd ~/projects/argocd-demo
   git add .
   git commit -m "Update application to version 2.0"
   git push origin main
   ```
   **Explanation**: 
   - Demonstrates the GitOps workflow using local Git repository
   - Shows how to make changes locally
   - Updates both application code and deployment configuration
   - Changes are automatically synced by Argo CD from the local repository

## Success Criteria
You have completed the exercise successfully when:
1. Your application is deployed and accessible
2. Making changes through Git results in automatic updates
3. Manual changes to the cluster are automatically reverted
4. You can see the application and its resources in the Argo CD UI

## Troubleshooting Tips

### Common Ubuntu-specific Issues:

1. Permission Issues:
   ```bash
   # Fix Docker permissions
   sudo chmod 666 /var/run/docker.sock
   
   # Fix directory permissions
   sudo chown -R $USER:$USER ~/projects/argocd-demo
   ```
   **Explanation**: Resolves common permission issues with Docker and project files

2. Network Issues:
   ```bash
   # Check Minikube network
   minikube ssh "ping -c 4 8.8.8.8"
   
   # Check Docker network
   docker network ls
   ```
   **Explanation**: Helps identify network connectivity issues

3. Storage Issues:
   ```bash
   # Check available disk space
   df -h
   
   # Clean up Docker
   docker system prune -af
   ```
   **Explanation**: Manages storage-related issues

### General Troubleshooting:
- Check Argo CD UI for sync status and errors
- Use `kubectl describe` for detailed resource information
- Verify image tags and registry access
- Check pod logs for application issues
- Review system logs: `journalctl -xe`

## Next Steps
After completing this exercise, you can:
1. Add health checks to your application
2. Implement staging environments
3. Add configuration management
4. Explore Argo CD's advanced features like ApplicationSets
