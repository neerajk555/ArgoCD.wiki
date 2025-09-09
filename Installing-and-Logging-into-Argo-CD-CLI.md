## Objective
Learn how to install the Argo CD CLI tool and perform initial login on Ubuntu.

## Prerequisites
- Ubuntu operating system
- Sudo privileges
- kubectl installed
- Argo CD server already installed on your cluster

## Steps

### 1. Download the Argo CD CLI

```bash
# Download the latest version of Argo CD CLI
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
```

### 2. Make the Binary Executable

```bash
# Add execute permissions to the binary
chmod +x argocd-linux-amd64
```

### 3. Move to System Path

```bash
# Move the binary to a location in your system PATH
sudo mv argocd-linux-amd64 /usr/local/bin/argocd
```

### 4. Verify Installation

```bash
# Verify that the installation was successful
argocd version
```

### 5. Get the Initial Admin Password
```bash
# Retrieve the initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### 6. Port Forward Argo CD API Server
```bash
# Set up port forwarding to access the Argo CD API server
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### 7. Login to Argo CD
```bash
# Login using the CLI (username: admin)
argocd login localhost:8080
```

### 8. Change the Password (Recommended)
```bash
# Change the admin password
argocd account update-password
```

## Verification

To verify everything is working correctly:

1. Check the CLI version:
```bash
argocd version
```

2. List available clusters:
```bash
argocd cluster list
```

3. List applications:
```bash
argocd app list
```

## Common Issues and Troubleshooting

1. If you get SSL certificate warnings during login:
   - Use `--insecure` flag: `argocd login localhost:8080 --insecure`

2. If port 8080 is already in use:
   - Try a different port: `kubectl port-forward svc/argocd-server -n argocd 8081:443`
   - Update the login command accordingly: `argocd login localhost:8081`

3. If you can't retrieve the initial password:
   - Ensure you're in the correct namespace
   - Verify the secret exists: `kubectl get secrets -n argocd`

## Next Steps
- Create your first application
- Configure SSO
- Set up projects
- Define RBAC policies

Remember to keep your Argo CD CLI version in sync with your Argo CD server version for the best compatibility.
