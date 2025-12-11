# ArgoCD Beginner Lab Exercise

## Lab Overview

**Objective:** Deploy and manage a simple application using ArgoCD to understand GitOps principles.

**What you'll learn:**
- How to deploy an application using ArgoCD
- How ArgoCD monitors Git repositories
- How to sync applications manually and automatically
- How to see application health and status
- How to update applications through Git

**Time Required:** 30-45 minutes

**Prerequisites:**
- ArgoCD installed on Minikube (follow the installation guide)
- kubectl configured
- Basic understanding of Kubernetes
- ArgoCD CLI installed (optional but helpful)

---

## Lab Architecture

```
GitHub Repository (Source of Truth)
         ↓
    ArgoCD Server
         ↓
  Kubernetes Cluster (Minikube)
         ↓
   Running Application
```

---

## Part 1: Understanding the Sample Application

### Step 1: Fork/Clone the Sample Repository

We'll use ArgoCD's official example repository which contains several sample applications.

#### Option A: Use the Public Repository Directly (Easier)

We'll use: `https://github.com/argoproj/argocd-example-apps.git`

This contains multiple sample applications. We'll deploy the "guestbook" application.

#### Option B: Fork the Repository (Recommended for Learning)

1. Go to: https://github.com/argoproj/argocd-example-apps
2. Click "Fork" button (top right)
3. This creates a copy in your GitHub account
4. You'll use: `https://github.com/YOUR-USERNAME/argocd-example-apps.git`

**For this lab, we'll use Option A (public repository) to keep it simple.**

### Step 2: Understand What We're Deploying

The guestbook application contains:
- **Deployment:** Runs the guestbook application (2 replicas)
- **Service:** Exposes the application within the cluster

Let's look at the structure:
```
guestbook/
  ├── guestbook-ui-deployment.yaml  (Application deployment)
  └── guestbook-ui-svc.yaml         (Service to expose the app)
```

---

## Part 2: Access ArgoCD UI

### Step 1: Start Port Forwarding

Open a terminal and run:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Keep this terminal open!** This command must run continuously.

### Step 2: Get Admin Password

Open a **NEW terminal** and run:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

**Copy the password** - you'll need it in the next step.

### Step 3: Open ArgoCD UI

1. Open your browser
2. Go to: `https://localhost:8080`
3. You'll see a security warning (because of self-signed certificate)
   - Click "Advanced" → "Proceed to localhost"
4. You'll see the ArgoCD login page

### Step 4: Login

- **Username:** `admin`
- **Password:** Paste the password from Step 2
- Click **"SIGN IN"**

**What you should see:** The ArgoCD dashboard with no applications yet.

---

## Part 3: Deploy Your First Application (Via UI)

### Step 1: Create a New Application

1. Click the **"+ NEW APP"** button (top left)
2. You'll see a form with many fields

### Step 2: Fill in Application Details

Fill in the **GENERAL** section:

| Field | Value | Explanation |
|-------|-------|-------------|
| **Application Name** | `guestbook` | Name for your application |
| **Project Name** | `default` | ArgoCD project (use default for now) |
| **Sync Policy** | `Manual` | We'll sync manually to understand the process |

### Step 3: Fill in Source Details

Scroll down to the **SOURCE** section:

| Field | Value | Explanation |
|-------|-------|-------------|
| **Repository URL** | `https://github.com/argoproj/argocd-example-apps.git` | Git repository URL |
| **Revision** | `HEAD` | Use the latest commit |
| **Path** | `guestbook` | Folder in the repo containing Kubernetes manifests |

### Step 4: Fill in Destination Details

Scroll down to the **DESTINATION** section:

| Field | Value | Explanation |
|-------|-------|-------------|
| **Cluster URL** | `https://kubernetes.default.svc` | Your Kubernetes cluster (select from dropdown) |
| **Namespace** | `default` | Kubernetes namespace to deploy to |

### Step 5: Review and Create

1. Scroll to the top
2. Click **"CREATE"** button

**What happens next:** 
- ArgoCD creates the application configuration
- You'll be redirected to the application view
- You'll see the application is **"OutOfSync"** (yellow/orange)

---

## Part 4: Understanding Application Status

### What You're Seeing

In the ArgoCD UI, you should see:

1. **Application Card:** Shows `guestbook` application
2. **Status Icons:**
   - **Sync Status:** `OutOfSync` (Yellow) - means Git doesn't match cluster
   - **Health Status:** `Missing` (Gray) - resources don't exist yet

### Why "OutOfSync"?

- ArgoCD has read your Git repository
- It knows what SHOULD be deployed
- But nothing is deployed yet in Kubernetes
- The "desired state" (Git) doesn't match "actual state" (cluster)

---

## Part 5: Sync Your Application

### Step 1: Click on Your Application

Click on the `guestbook` application card to view details.

**What you'll see:**
- A visual representation of resources
- Currently empty or showing pending resources
- Resources are grayed out (not created yet)

### Step 2: Sync the Application

1. Click **"SYNC"** button (top of screen)
2. A sync options panel appears
3. Leave all options as default
4. Click **"SYNCHRONIZE"** button

### Step 3: Watch the Sync Process

You'll see:
- Progress indicators
- Resources being created one by one
- Status changing from gray → yellow → green

**This takes 30-60 seconds.**

### Step 4: Verify Sync Completion

Once complete, you should see:
- **Sync Status:** `Synced` (Green checkmark)
- **Health Status:** `Healthy` (Green heart)
- All resources showing green

---

## Part 6: Explore the Application in ArgoCD UI

### View Application Resources

In the application view, you should see:

```
Service (guestbook-ui)
    ↓
Deployment (guestbook-ui)
    ↓
ReplicaSet
    ↓
Pods (2 pods)
```

### Click on Each Resource

Try clicking on different resources:

1. **Click on Service:**
   - See service details
   - Ports, selectors, etc.

2. **Click on Deployment:**
   - See replica count: 2
   - Container image
   - Environment variables

3. **Click on a Pod:**
   - See pod status
   - Logs available (click "LOGS" tab)
   - Events

### View Application Logs

1. Click on any Pod
2. Click **"LOGS"** tab
3. See real-time application logs

---

## Part 7: Access Your Application

### Step 1: Check Pods are Running

Open a terminal and run:

```bash
kubectl get pods -l app=guestbook-ui
```

**Expected Output:**
```
NAME                            READY   STATUS    RESTARTS   AGE
guestbook-ui-6c9c5cdbb5-abc12   1/1     Running   0          2m
guestbook-ui-6c9c5cdbb5-xyz34   1/1     Running   0          2m
```

### Step 2: Check the Service

```bash
kubectl get svc guestbook-ui
```

**Expected Output:**
```
NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
guestbook-ui   ClusterIP   10.96.123.456   <none>        80/TCP    3m
```

### Step 3: Port Forward to Access Application

```bash
kubectl port-forward svc/guestbook-ui 8081:80
```

**Keep this terminal open!**

### Step 4: Open the Application

1. Open a new browser tab
2. Go to: `http://localhost:8081`
3. You should see the Guestbook application

**What you should see:** A simple web page with the ArgoCD logo and a welcome message.

---

## Part 8: Make Changes and See GitOps in Action

Now let's see how ArgoCD detects changes in Git!

### Step 1: View Current Deployment

In the ArgoCD UI:
1. Click on the **Deployment** resource
2. Look at the **YAML** tab
3. Find the `replicas:` field - it should say `2`

### Step 2: Scale the Application Manually (Wrong Way)

Let's try the "wrong way" first to understand GitOps:

```bash
kubectl scale deployment guestbook-ui --replicas=3
```

### Step 3: Check What Happened

Go back to ArgoCD UI:
- Wait 10-15 seconds
- The application status changes to **"OutOfSync"** (Yellow)
- ArgoCD detected the difference!

**Why?** 
- Git says: 2 replicas
- Cluster has: 3 replicas
- They don't match!

### Step 4: Let ArgoCD Fix It (Self-Healing)

Click **"SYNC"** button to restore the desired state.

ArgoCD will scale back to 2 replicas (what's in Git).

**Key Learning:** Manual changes are detected and can be reverted!

---

## Part 9: Make Changes the GitOps Way

### Understanding the Problem

We can't easily modify the public example repository. So let's use ArgoCD CLI to demonstrate the concept.

### Step 1: Create Local Manifests

Create a new directory for your own application:

```bash
mkdir -p ~/my-guestbook
cd ~/my-guestbook
```

### Step 2: Create a Deployment File

Create a file named `deployment.yaml`:

```bash
cat > deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-guestbook
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-guestbook
  template:
    metadata:
      labels:
        app: my-guestbook
    spec:
      containers:
      - name: guestbook
        image: gcr.io/heptio-images/ks-guestbook-demo:0.2
        ports:
        - containerPort: 80
EOF
```

### Step 3: Create a Service File

Create a file named `service.yaml`:

```bash
cat > service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: my-guestbook
spec:
  type: NodePort
  selector:
    app: my-guestbook
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
EOF
```

### Step 4: Initialize Git Repository (Local)

```bash
git init
git add .
git commit -m "Initial guestbook application"
```

### Step 5: Create a New ArgoCD Application (Local Path)

Since we're using Minikube, we can't easily push to GitHub from the lab. Instead, let's understand the concept and continue with the existing application.

**Concept Explanation:**

In a real GitOps workflow:
1. You push changes to Git repository
2. ArgoCD automatically detects changes (if auto-sync enabled)
3. Or you manually sync to apply changes
4. Changes are deployed to Kubernetes

---

## Part 10: Enable Auto-Sync

Let's enable automatic synchronization!

### Step 1: Edit Application Settings

In ArgoCD UI:
1. Go to your `guestbook` application
2. Click **"APP DETAILS"** button (top)
3. Click **"EDIT"** (next to the app name)

### Step 2: Enable Auto-Sync

1. Scroll to **"SYNC POLICY"** section
2. Click **"ENABLE AUTO-SYNC"**
3. You'll see checkboxes:
   - ✅ **Prune Resources:** Delete resources removed from Git
   - ✅ **Self Heal:** Revert manual changes

4. Enable both checkboxes
5. Click **"SAVE"**

### Step 3: Test Self-Healing

Now try scaling manually again:

```bash
kubectl scale deployment guestbook-ui --replicas=4
```

**Watch the ArgoCD UI:**
- Wait 10-15 seconds
- ArgoCD will automatically revert to 2 replicas!
- You'll see it briefly go OutOfSync, then sync automatically

**This is self-healing in action!**

---

## Part 11: View Application History

### Step 1: Open History Tab

In ArgoCD UI:
1. Click on your `guestbook` application
2. Click **"HISTORY AND ROLLBACK"** tab (top)

### Step 2: View Sync History

You'll see a list of all sync operations:
- Timestamp
- Revision (Git commit)
- User who triggered it
- Status

### Step 3: View Details

Click on any history entry to see:
- What resources were changed
- The Git commit SHA
- Who made the change

---

## Part 12: Clean Up

### Step 1: Delete the Application (Via UI)

1. Go to the `guestbook` application
2. Click **"DELETE"** button (top)
3. A confirmation dialog appears
4. Type the application name to confirm
5. Check **"Cascade"** option (this deletes Kubernetes resources too)
6. Click **"OK"**

### Step 2: Verify Deletion

Check in Kubernetes:

```bash
kubectl get pods -l app=guestbook-ui
```

**Expected Output:** `No resources found`

The application and all its resources are deleted!

---

## Part 13: Deploy Application via CLI (Bonus)

Let's redeploy using the command line!

### Step 1: Create Application via CLI

```bash
argocd app create guestbook-cli \
  --repo https://github.com/argoproj/argocd-example-apps.git \
  --path guestbook \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default
```

### Step 2: View Application Status

```bash
argocd app get guestbook-cli
```

**Output shows:**
- Sync status
- Health status
- Resources

### Step 3: Sync via CLI

```bash
argocd app sync guestbook-cli
```

Watch it sync in real-time!

### Step 4: View in UI

Check the ArgoCD UI - you'll see the new application!

### Step 5: Clean Up

```bash
argocd app delete guestbook-cli --cascade
```

---

## Part 14: Understanding Key Concepts

### Sync Status Meanings

| Status | Icon | Meaning |
|--------|------|---------|
| **Synced** | Green ✓ | Git matches cluster |
| **OutOfSync** | Yellow ⚠ | Git doesn't match cluster |
| **Unknown** | Gray ? | Unable to determine |

### Health Status Meanings

| Status | Icon | Meaning |
|--------|------|---------|
| **Healthy** | Green ♥ | All resources running properly |
| **Progressing** | Blue ↻ | Resources being created/updated |
| **Degraded** | Red ✗ | Some resources failing |
| **Missing** | Gray - | Resources don't exist |
| **Suspended** | Purple ⏸ | Resources intentionally suspended |

### Sync Policies

| Policy | Behavior |
|--------|----------|
| **Manual** | You trigger sync manually |
| **Auto-Sync** | ArgoCD syncs automatically when changes detected |
| **Auto-Prune** | Delete resources removed from Git |
| **Self-Heal** | Revert manual cluster changes |

---

## Part 15: Common Tasks Reference

### Check Application Status

```bash
# List all applications
argocd app list

# Get specific application details
argocd app get <app-name>

# Watch application status
argocd app wait <app-name>
```

### Sync Operations

```bash
# Sync application
argocd app sync <app-name>

# Sync and wait for completion
argocd app sync <app-name> --wait

# Force sync (even if already synced)
argocd app sync <app-name> --force
```

### Application Logs

```bash
# View application logs
argocd app logs <app-name>

# Follow logs in real-time
argocd app logs <app-name> --follow
```

### Rollback

```bash
# List history
argocd app history <app-name>

# Rollback to specific revision
argocd app rollback <app-name> <revision-id>
```

---

## Lab Challenges (Practice Exercises)

### Challenge 1: Deploy Another Application

Deploy the "helm-guestbook" application from the same repository:
- Path: `helm-guestbook`
- Use auto-sync
- Enable self-heal

### Challenge 2: Monitor Resource Changes

1. Deploy an application
2. Manually delete a pod
3. Watch ArgoCD recreate it
4. Check the sync history

### Challenge 3: Test Prune

1. Create an application with multiple resources
2. Enable auto-prune
3. If you could edit the Git repo, remove one resource
4. Watch ArgoCD delete it from the cluster

### Challenge 4: Multiple Environments

Create two applications from the same repo:
- `guestbook-dev` → namespace `dev`
- `guestbook-prod` → namespace `prod`

(First create the namespaces: `kubectl create ns dev && kubectl create ns prod`)

---

## Troubleshooting Common Issues

### Application Stuck in "Progressing"

**Check:**
```bash
kubectl get pods -n <namespace>
kubectl describe pod <pod-name> -n <namespace>
```

**Common causes:**
- Image pull errors
- Insufficient resources
- Configuration errors

### Application Shows "OutOfSync" Constantly

**Reasons:**
- Someone is making manual changes
- Auto-sync is disabled
- Sync is failing

**Fix:**
- Enable self-heal
- Check sync errors in UI
- Review application logs

### Can't Access ArgoCD UI

**Verify port-forward is running:**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Check ArgoCD pods:**
```bash
kubectl get pods -n argocd
```

---

## Key Takeaways

✅ **GitOps Principles:**
- Git is the single source of truth
- Declarative infrastructure
- Automated deployment and synchronization

✅ **ArgoCD Benefits:**
- Visibility into application state
- Easy rollback to previous versions
- Automated drift detection and correction
- Audit trail of all changes

✅ **Best Practices:**
- Always use Git for changes (not kubectl)
- Enable auto-sync for automated deployments
- Use self-heal to prevent manual drift
- Organize applications by environment/team

---

## Next Steps

After completing this lab:

1. **Learn about ApplicationSets:** Deploy multiple applications with one definition
2. **Explore ArgoCD Projects:** Multi-tenancy and RBAC
3. **Try Helm Charts:** Deploy Helm applications with ArgoCD
4. **Set up Webhooks:** Instant sync when Git changes
5. **Configure SSO:** Integrate with your identity provider
6. **Learn Sync Waves:** Control deployment order with hooks

---

## Additional Resources

- **ArgoCD Best Practices:** https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/
- **ArgoCD Examples:** https://github.com/argoproj/argocd-example-apps
- **GitOps Principles:** https://www.gitops.tech/
- **Kubernetes Basics:** https://kubernetes.io/docs/tutorials/kubernetes-basics/

---

## Congratulations! 🎉

You've completed the ArgoCD beginner lab! You now understand:
- How to deploy applications with ArgoCD
- GitOps workflow
- Sync and health status
- Self-healing capabilities
- Basic troubleshooting

Keep practicing and exploring more ArgoCD features!

**Happy GitOps-ing! 🚀**
