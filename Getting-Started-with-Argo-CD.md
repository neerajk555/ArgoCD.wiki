## Prerequisites
- Argo CD installed on Ubuntu machine
- kubectl configured
- Access to a Kubernetes cluster
- Git repository for storing your application manifests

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

## 2. Create a Sample Application Repository

1. Create a new Git repository (e.g., on GitHub)
2. Create a directory structure:
```
my-argocd-app/
├── deployment.yaml
└── service.yaml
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

## 3. Create an Application in Argo CD

You can create an application either through the UI or using CLI:

### Using UI:
1. Click '+ NEW APP' button in the Argo CD UI
2. Fill in the following details:
   - Application Name: simple-app
   - Project: default
   - Sync Policy: Automatic
   - Repository URL: (your git repo URL)
   - Path: my-argocd-app
   - Destination: (your cluster URL)
   - Namespace: default

### Using CLI:
```bash
argocd app create simple-app \
  --repo https://github.com/YOUR_USERNAME/YOUR_REPO.git \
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

## 6. Making Changes and Observing GitOps

1. Update the `deployment.yaml` in your Git repository (e.g., change replicas or image version)
2. Commit and push changes
3. If auto-sync is enabled, Argo CD will automatically detect and apply changes
4. If not, manually sync through UI or CLI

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

## Common Troubleshooting

1. **Application Out of Sync**
   - Check Git repository connectivity
   - Verify manifest syntax
   - Check application logs: `argocd app logs simple-app`

2. **Authentication Issues**
   - Verify Git credentials
   - Check Kubernetes cluster access
   - Confirm proper RBAC settings

3. **Sync Failures**
   - Check application events: `argocd app events simple-app`
   - Verify resource dependencies
   - Check for namespace issues