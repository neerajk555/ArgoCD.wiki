## Objective
Learn how to install the Argo CD CLI tool and perform initial login on Ubuntu.

## Prerequisites
- Ubuntu operating system
- Sudo privileges
- kubectl installed
- Argo CD server already installed on your cluster

## Steps

### 1. Installation Method A (Recommended) - Using Installation Script

```bash
# Download and run the official installation script
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64
```

### 2. Installation Method B (Manual Installation)

If the script method doesn't work, follow these manual steps:

```bash
# Download the latest version of Argo CD CLI
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64

# Add execute permissions to the binary
chmod +x argocd-linux-amd64

# Move the binary to a location in your system PATH
sudo mv argocd-linux-amd64 /usr/local/bin/argocd
```

### 3. Verify Installation

```bash
# First, verify the binary is in place
ls -l /usr/local/bin/argocd

# Check if /usr/local/bin is in your PATH
echo $PATH | grep "/usr/local/bin"

# Try the version command
argocd version

# If the above doesn't work, try with full path
/usr/local/bin/argocd version

# If still not working, try opening a new terminal to refresh PATH
# Then run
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
