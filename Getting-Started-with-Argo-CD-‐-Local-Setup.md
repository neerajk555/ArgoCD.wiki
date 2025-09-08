## Prerequisites
- Argo CD installed on Ubuntu machine
- kubectl configured
- Access to a Kubernetes cluster
- Git installed locally

## 1. Access the Argo CD UI

First, let's get the initial admin password and access the UI:

```bash
# Get the auto-generated admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Port forward the Argo CD API server
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Now you can access the Argo CD UI at: https://localhost:8080
- Username: admin
- Password: (use the password retrieved above)

## 2. Create a Local Git Repository with Sample Application

1. Create a new directory and initialize a local Git repository:
```bash
mkdir ~/argocd-local-demo
cd ~/argocd-local-demo
git init
```

2. Create the application structure:
```bash
mkdir my-argocd-app
cd my-argocd-app
```

3. Add the following content to `deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: simple-app
  labels:
    app: simple-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: simple-app
  template:
    metadata:
      labels:
        app: simple-app
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

4. Add the following content to `service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: simple-app-service
spec:
  selector:
    app: simple-app
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
```

## 3. Configure Argo CD to Use Local Repository

1. First, expose your local Git repository. You can do this using a simple Git daemon:
```bash
# Start Git daemon in the repository directory
cd ~/argocd-local-demo
git daemon --reuseaddr --base-path=. --export-all --verbose --enable=receive-pack
```

2. Create the application in Argo CD:

### Using UI:
1. Click '+ NEW APP' button in the Argo CD UI
2. Fill in the following details:
   - Application Name: simple-app
   - Project: default
   - Sync Policy: Automatic
   - Repository URL: git://localhost/
   - Path: my-argocd-app
   - Destination: https://kubernetes.default.svc
   - Namespace: default

### Using CLI:
```bash
argocd app create simple-app \
  --repo git://localhost/ \
  --path my-argocd-app \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default
```

## 4. Sync the Application

If you didn't enable auto-sync, manually sync your application:

1. Through UI: Click 'SYNC' button
2. Through CLI:
```bash
argocd app sync simple-app
```

## 5. Verify the Deployment

```bash
# Check the application status
kubectl get deployments
kubectl get services
kubectl get pods
```

## 6. Making Local Changes and Observing GitOps

1. Update the deployment (e.g., change replicas):
```bash
# Edit deployment.yaml to change replicas from 2 to 3
cd ~/argocd-local-demo/my-argocd-app
# Make your changes to deployment.yaml
git add deployment.yaml
git commit -m "Updated replicas"
```

2. Argo CD will detect the changes and sync automatically if auto-sync is enabled
3. If not, manually sync through UI or CLI

## 7. Useful Argo CD Commands

```bash
# List applications
argocd app list

# Get application status
argocd app get simple-app

# Show application history
argocd app history simple-app

# Delete application
argocd app delete simple-app

# Get cluster information
argocd cluster list
```

## Best Practices

1. **Repository Structure**
   - Keep Kubernetes manifests in a dedicated repository
   - Use clear directory structure for multiple applications
   - Consider using Helm charts for complex applications

2. **Sync Policies**
   - Start with manual sync for critical applications
   - Use auto-sync for dev environments
   - Configure pruning and self-healing as needed

3. **Security**
   - Change the admin password
   - Set up SSO if possible
   - Use proper RBAC configurations

4. **Monitoring**
   - Configure notifications
   - Set up monitoring for the Argo CD instance
   - Regular audit of applications and their states

## Troubleshooting Local Setup

1. **Git Daemon Issues**
   - Ensure git daemon is running and accessible
   - Check firewall settings if needed
   - Verify the repository path is correct

2. **Repository Access**
   - Test local repository access: `git clone git://localhost/`
   - Check git daemon logs for connection issues
   - Ensure proper file permissions

3. **Sync Issues**
   - Verify local changes are committed
   - Check application events: `argocd app events simple-app`
   - Review git daemon status

## Best Practices for Local Setup

1. **Repository Management**
   - Keep your local repository well-organized
   - Make regular commits
   - Consider backing up your local repository

2. **Testing**
   - Test changes locally before committing
   - Use `kubectl` to verify resources
   - Monitor application health in Argo CD UI

3. **Security**
   - Use local setup for development/testing only
   - Consider moving to a proper Git server for production
   - Regularly update Argo CD and dependencies
