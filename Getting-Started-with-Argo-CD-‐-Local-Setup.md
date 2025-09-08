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

3. Understanding YAML Files in Kubernetes and Argo CD:

The YAML files we're creating are Kubernetes manifests that define the desired state of our application. In GitOps with Argo CD:
- These YAML files serve as the "source of truth" for your application configuration
- Argo CD continuously monitors these files and ensures your cluster matches this configuration
- Any changes to these files trigger Argo CD to update your application automatically

We'll create two essential files:
- `deployment.yaml`: Defines how your application should run (containers, replicas, resources)
- `service.yaml`: Defines how your application should be accessed (networking)

First, add the following content to `deployment.yaml`:
```yaml
# Specifies the API version for Deployment objects
apiVersion: apps/v1
# Defines that this is a Deployment resource
kind: Deployment
metadata:
  # Sets the name of the deployment
  name: simple-app
  # Labels are key/value pairs for identifying the deployment
  labels:
    app: simple-app
spec:
  # Number of identical pods to maintain
  replicas: 2
  # Defines how the Deployment identifies which Pods to manage
  selector:
    matchLabels:
      # Must match the pod labels below
      app: simple-app
  # Template for creating new pods
  template:
    metadata:
      # Labels attached to the pods
      labels:
        app: simple-app
    spec:
      # List of containers in the pod
      containers:
      - # Container name
        name: nginx
        # Docker image to use
        image: nginx:1.21
        # Network ports to expose
        ports:
        - # Port the container listens on
          containerPort: 80
```

4. Next, we need to make our application accessible. This is where `service.yaml` comes in. While the Deployment manages your application's running instances, the Service provides a stable way to access these instances. Add the following content to `service.yaml`:
```yaml
# Core API version for basic Kubernetes resources
apiVersion: v1
# Defines this as a Service resource
kind: Service
metadata:
  # Name of the service
  name: simple-app-service
spec:
  # Defines which pods to target based on their labels
  selector:
    # Targets pods with label app: simple-app
    app: simple-app
  # Port configuration
  ports:
  - # Port that will be exposed by the service
    port: 80
    # Port on the pod that will receive the traffic
    targetPort: 80
  # Service type:
  # - ClusterIP (default): Internal cluster IP only
  # - NodePort: Exposes the service on each Node's IP
  # - LoadBalancer: Exposes externally through cloud provider's load balancer
  # - ExternalName: Maps to an external name
  type: ClusterIP
```

Understanding the Relationship:
1. The Deployment (`deployment.yaml`) creates and manages multiple instances (pods) of your application
2. The Service (`service.yaml`) provides a single, stable entry point to access these pods
3. They work together through labels:
   - Deployment adds label `app: simple-app` to all pods it creates
   - Service routes traffic to any pods with matching label `app: simple-app`
   - This way, even if pods are replaced or scaled, the service always finds the right pods

Benefits of This Approach:
- **Scalability**: You can change the number of replicas in deployment.yaml, and the Service automatically balances traffic
- **High Availability**: If a pod fails, Deployment creates a new one, and Service redirects traffic automatically
- **Zero-Downtime Updates**: You can update the application image, and pods are replaced gradually
- **GitOps Workflow**: All changes are version-controlled and automatically applied by Argo CD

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

## Next Steps

1. Explore more complex deployments using:
   - Helm charts
   - Kustomize
   - Multiple environments

2. Learn about:
   - Application sets
   - Sync waves
   - Resource hooks
   - Health checks customization

3. Set up:
   - Notifications
   - Monitoring
   - Integration with CI pipelines
