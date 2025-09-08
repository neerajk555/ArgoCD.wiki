# Argo CD Quickstart Guide

This guide walks you through setting up Argo CD and deploying your first apps using Helm and Kustomize.

## 1. Fork the Repository

Start by forking the Argo examples repo:

[Argo Examples Repository](https://github.com/devopsjourney1/argo-examples)

## 2. Install Argo CD on Kubernetes

Make sure Docker and Kubernetes (e.g., via Docker Desktop or Minikube) are up and running.

Then run the following commands in your terminal:

```bash
# Create Argo CD namespace
kubectl create namespace argocd

# Install Argo CD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Create a dev namespace for your app
kubectl create namespace dev
```
## 3. Access the Argo CD Web UI

Argo CD runs as a service inside the cluster. To access it:

```bash
kubectl port-forward service/argocd-server -n argocd 8080:443
```

Then open your browser and go to: [http://localhost:8080/](http://localhost:8080/)

> **Note:** You may need to bypass a certificate warning (especially in Chrome; Firefox handles this more gracefully).

## 4. Login to Argo CD

- **Username:** `admin`
- **Password:** Run this to retrieve and decode the initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

> **Note:** Ignore the % symbol if it appears at the end of the password.

5️⃣ Deploy Your First App (Helm)
We’ll deploy a Helm-based app first.

Steps in the Argo CD UI:
Click "New App".
Name: helm-webapp-dev
Project: default
Sync Policy: Select Manual (recommended for first-time setup).
Auto-create namespace: ✅ (check this to create the namespace automatically)
Repository URL: Your forked GitHub repo
Path: helm-webapp
Cluster URL: Use the suggested default (in-cluster)
Namespace: dev
Values file: values-dev.yaml
You should see that Argo CD detects this as a Helm deployment.

Click Create.

6️⃣ Sync the Application
After creation, the app will show as OutOfSync (because Sync is manual). To apply it:

Click "Sync"
Then click "Synchronize"
You’ll now see a graphical view of the app, including services, replica sets, deployments, and pods.

You can verify in the terminal:

kubectl get all -n dev
## 7. Access the Deployed App

```bash
kubectl port-forward service/myhelmapp 8888:80 -n dev
```

Then visit: [http://localhost:8888/](http://localhost:8888/)

## 8. Enable Auto-Sync and Trigger a Change

### Enable Auto-Sync:
1. In the Argo CD UI, go to your app
2. Click App Details → Enable Auto-Sync

### Make a Change:
1. In GitHub, open `values-dev.yaml`
2. Change `replicaCount` from 5 to 2
3. Commit the change
4. Go back to Argo CD and refresh — you should now see the pod count automatically drop to 2!

9️⃣ Roll Back a Change
Want to revert to 5 pods?

You have 2 options:

Option 1: Revert in Git
Just undo the commit or change replicaCount back to 5 and push.

Option 2: Use Argo CD UI
Click History
Find the previous revision
Click the 3-dot menu → Rollback
Confirm the action
🔁 Argo CD Will Reconcile to Git
If Auto-Sync is ON and Git says replicas: 2, Argo CD will eventually bring the cluster back to 2 pods — Git is the source of truth.

🎯 Deploy Another App (Kustomize)
Let’s now deploy using Kustomize.

Steps:
Click "New App"
Name: kustom-app-dev
Project: default
Sync Policy: Automatic
Repository URL: Your fork of the same repo
Path: overlays
Cluster URL: Use the default suggestion
Namespace: dev
Auto-create namespace: ✅ (check this)
Leave Kustomize options as-is
Then click Create.

You now have two apps deployed using Argo CD — one via Helm, and one via Kustomize!

🧠 Final Notes
✅ Argo CD is ideal for managing multiple environments (dev, staging, prod)
🔐 Most teams start with auto-sync in dev and manual sync in prod
🛠 Git is your source of truth — no more manual kubectl apply!