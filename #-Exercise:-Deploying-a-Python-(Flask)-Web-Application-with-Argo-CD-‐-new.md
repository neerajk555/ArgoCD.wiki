
 
**Platform:** Ubuntu · Minikube · Argo CD · VS Code · local Git repository
 
In this exercise you build a small Flask web app, containerize it, deploy it to Kubernetes with Argo CD from a Git repo on your own machine, and then practice the core GitOps behaviors: automatic sync, self-healing, and rollout/rollback through Git.
 
> **Rewritten from:** [Exercise: Deploying a Python Web Application with Argo CD](https://github.com/neerajk555/ArgoCD/wiki/Exercise:-Deploying-a-Python-Web-Application-with-Argo-CD)
> The original has several steps that fail as written. See [What was fixed](#what-was-fixed-from-the-original-exercise).
 
---
 
## Table of contents
 
1. [What was fixed from the original exercise](#what-was-fixed-from-the-original-exercise)
2. [What you will build](#what-you-will-build)
3. [Part 0: Prerequisites and system setup](#part-0-prerequisites-and-system-setup)
4. [Part 1: Start the cluster, open Argo CD, set up VS Code](#part-1-start-the-cluster-open-argo-cd-set-up-vs-code)
5. [Part 2: Create the project and the Flask app](#part-2-create-the-project-and-the-flask-app)
6. [Part 3: Containerize the app](#part-3-containerize-the-app)
7. [Part 4: Kubernetes manifests](#part-4-kubernetes-manifests)
8. [Part 5: Local Git server](#part-5-local-git-server)
9. [Part 6: Create the Argo CD application](#part-6-create-the-argo-cd-application)
10. [Part 7: Verify the deployment](#part-7-verify-the-deployment)
11. [Part 8: Test self-healing](#part-8-test-self-healing)
12. [Part 9: Ship version 2.0 through Git](#part-9-ship-version-20-through-git)
13. [Part 10: Roll back through Git](#part-10-roll-back-through-git)
14. [Success criteria](#success-criteria)
15. [Troubleshooting](#troubleshooting)
16. [Clean up](#clean-up)
17. [Next steps](#next-steps)
---
 
## What was fixed from the original exercise
 
| # | Problem in the original | Why it fails | Fix used here |
|---|---|---|---|
| 1 | Repo URL `file:///git-server/flask-app.git`, "mounted" into Argo CD by putting the Git folder in a **ConfigMap** | `kubectl create configmap --from-file=<dir>` skips subdirectories (a Git repo is full of them), ConfigMaps are limited to 1 MiB, and the result is a frozen snapshot that never sees new commits. | Serve the repo with `git daemon` and use `git://<HOST_IP>/flask-app.git`. |
| 2 | Image `your-registry/flask-app:1.0`, then `docker push` | There is no registry called `your-registry`, so the push fails and the pods can never pull the image. | Build locally and load the image into Minikube with `minikube image load`. |
| 3 | `application.yaml` stored inside `k8s-manifests/` (the path Argo CD deploys) | Argo CD would try to deploy the Application object as part of the app. | Keep it in its own `argocd/` folder. |
| 4 | `flask==2.0.1` with an unpinned Werkzeug | Fails at startup: `ImportError: cannot import name 'url_quote' from 'werkzeug.urls'` (I reproduced this). | Pin modern versions: `flask==3.0.3` and `gunicorn==22.0.0` (tested together). |
| 5 | Service type `LoadBalancer` | On Minikube the external IP stays `<pending>` unless `minikube tunnel` runs. | `ClusterIP` plus `kubectl port-forward`. |
| 6 | `git init` then `git push -u origin main` | On many setups `git init` creates `master`, so pushing `main` fails. | `git init -b main`. |
| 7 | Empty `base/` and `overlays/` folders created | Git doesn't track empty folders, and nothing used them. | Removed. Kustomize overlays are a suggested next step. |
| 8 | Step 9 (v2.0) built `flask-app:2.0` locally but the cluster couldn't see it | Same registry problem as #2. | Build, load into Minikube, *then* push the manifest change. |
| 9 | `sudo chmod 666 /var/run/docker.sock` suggested as a fix | Makes the Docker socket world-writable (a security hole). | Add your user to the `docker` group instead. |
| 10 | Broken code blocks (`FROMpython`, indented `@app.route`, missing spaces before filenames in `sed`, a script with lines glued together) | Copy-pasting produces syntax errors. | All code was retyped and tested. |
| 11 | No `argocd login`, no `argocd` CLI install, no readiness/health checks | CLI commands would fail; rollouts can't tell whether a pod is actually healthy. | Added login, CLI install, and `/health` probes. |
 
**What I tested:** the Flask app under Gunicorn (both `/` and `/health` respond), the reproduced Werkzeug crash with the original pins, YAML validity of all manifests, and the whole Git flow (bare repo, push, `git daemon`, `ls-remote`, and a second push for v2.0). I could not run Docker, Minikube, or Argo CD in my environment, so those steps each include a **You should see** check for you to confirm.
 
---
 
## What you will build
 
```
 VS Code ──edit──▶ ~/projects/argocd-demo (working repo)
                          │  git push
                          ▼
              ~/git-server/flask-app.git (bare repo)
                          │  served by git daemon on :9418
                          ▼  git://$HOST_IP/flask-app.git
   ┌──────────────────── Minikube cluster ────────────────────┐
   │  Argo CD ── watches k8s-manifests/ in the repo           │
   │     └─▶ Deployment "flask-app" (2 pods, image flask-app) │
   │     └─▶ Service "flask-app-service" (port 80 → 5000)     │
   └───────────────────────────────────────────────────────────┘
```
 
Final project layout (created as you go):
 
```
argocd-demo/
├── .gitignore
├── app/
│   ├── .dockerignore
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── k8s-manifests/          ← Argo CD deploys this folder
│   ├── deployment.yaml
│   └── service.yaml
├── argocd/
│   └── application.yaml    ← the Argo CD Application (kept OUT of the deployed folder)
└── scripts/
    └── test-deployment.sh
```
 
---
 
## Part 0: Prerequisites and system setup
 
Run the check first. Only install what's missing.
 
```bash
for t in git docker kubectl minikube argocd python3; do
  printf "%-10s" "$t"; command -v $t >/dev/null && echo "installed" || echo "MISSING"
done
```
 
### 0.1 System packages
 
```bash
sudo apt update
sudo apt install -y curl git python3 python3-pip python3-venv tree docker.io
```
 
`python3-venv` is required on Ubuntu to create virtual environments.
 
### 0.2 Docker without sudo
 
```bash
sudo usermod -aG docker $USER
```
 
**Log out and log back in** (or reboot) so the group applies to every terminal, including VS Code's. As a quick stopgap for the current terminal only: `newgrp docker`.
 
Check:
 
```bash
docker run --rm hello-world
```
 
You should see `Hello from Docker!`.
 
### 0.3 kubectl
 
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```
 
### 0.4 Minikube
 
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64
minikube version
```
 
### 0.5 Argo CD CLI
 
```bash
curl -sSL -o /tmp/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 /tmp/argocd /usr/local/bin/argocd
rm /tmp/argocd
argocd version --client
```
 
### 0.6 Git identity
 
```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
```
 
---
 
## Part 1: Start the cluster, open Argo CD, set up VS Code
 
### 1.1 Start Minikube
 
```bash
minikube start --driver=docker
kubectl get nodes
```
 
You should see one node in `Ready` state.
 
### 1.2 Install Argo CD (skip if already installed)
 
```bash
kubectl get ns argocd 2>/dev/null || {
  kubectl create namespace argocd
  kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
}
kubectl wait --for=condition=available deployment --all -n argocd --timeout=300s
kubectl get pods -n argocd
```
 
You should see all `argocd-*` pods `Running`.
 
### 1.3 VS Code: extensions and terminals
 
Install helpful extensions:
 
```bash
code --install-extension ms-python.python
code --install-extension ms-azuretools.vscode-docker
code --install-extension redhat.vscode-yaml
code --install-extension ms-kubernetes-tools.vscode-kubernetes-tools
```
 
Use separate terminals for long-running commands (**Terminal → New Terminal**, split with `Ctrl+Shift+5`). Rename each via right-click → **Rename**:
 
| Terminal | Purpose | Runs |
|---|---|---|
| **T1: main** | Everyday commands | git, docker, kubectl, argocd |
| **T2: argocd-ui** | Argo CD access | `kubectl port-forward` (stays running) |
| **T3: git-server** | Serves your repo | `git daemon` (stays running) |
 
### 1.4 Open the Argo CD UI and log in with the CLI
 
**T2:**
 
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
 
**T1:**
 
```bash
ARGO_PWD=$(kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d)
echo "$ARGO_PWD"
argocd login localhost:8080 --username admin --password "$ARGO_PWD" --insecure
```
 
You should see `'admin:login' logged in successfully`. The UI is at **https://localhost:8080** (accept the self-signed certificate warning). Username `admin`, password from above.
 
> If the initial-admin secret doesn't exist, you (or a previous setup) already changed the password. Use that password.
 
---
 
## Part 2: Create the project and the Flask app
 
### 2.1 Create the project and initialize Git
 
```bash
mkdir -p ~/projects/argocd-demo/{app,k8s-manifests,argocd,scripts}
cd ~/projects/argocd-demo
git init -b main
printf 'venv/\n__pycache__/\n*.pyc\n' > .gitignore
tree -a -I .git
code .
```
 
`code .` opens the project in VS Code. From here on, create files in VS Code (**Explorer → right-click folder → New File**) and paste the contents below. The integrated terminal (`` Ctrl+` ``) opens in the project root.
 
### 2.2 `app/requirements.txt`
 
```text
flask==3.0.3
gunicorn==22.0.0
```
 
### 2.3 `app/app.py`
 
```python
import os
 
from flask import Flask, jsonify
 
app = Flask(__name__)
 
VERSION = "1.0"
 
 
@app.route("/")
def hello():
    return f"Hello from Argo CD Demo App! Version: {VERSION}\n"
 
 
@app.route("/health")
def health():
    # Used by Kubernetes readiness/liveness probes
    return jsonify(status="ok", version=VERSION)
 
 
if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))
    app.run(host="0.0.0.0", port=port)
```
 
> **Python indentation:** use 4 spaces. `@app.route` starts at column 0, and the function body is indented.
 
### 2.4 `app/.dockerignore`
 
```text
venv/
__pycache__/
*.pyc
```
 
### 2.5 Test locally in a virtual environment (T1)
 
```bash
cd ~/projects/argocd-demo/app
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python app.py
```
 
In VS Code, if it asks which Python interpreter to use, choose the one in `app/venv`. (Or `Ctrl+Shift+P` → **Python: Select Interpreter**.)
 
The app is now running on port 5000. In a **new temporary terminal**:
 
```bash
curl localhost:5000/
curl localhost:5000/health
```
 
**You should see:**
 
```
Hello from Argo CD Demo App! Version: 1.0
{"status":"ok","version":"1.0"}
```
 
Stop the app with `Ctrl+C` in T1 and leave the virtual environment:
 
```bash
deactivate
cd ~/projects/argocd-demo
```
 
---
 
## Part 3: Containerize the app
 
### 3.1 `app/Dockerfile`
 
```dockerfile
FROM python:3.12-slim
 
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
 
WORKDIR /app
 
# Install dependencies first (better layer caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
 
COPY . .
 
EXPOSE 5000
 
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```
 
### 3.2 Build and test the container (T1)
 
```bash
cd ~/projects/argocd-demo
docker build -t flask-app:1.0 ./app
docker run --rm -d -p 5001:5000 --name flask-test flask-app:1.0
sleep 2
curl localhost:5001/
docker stop flask-test
```
 
**You should see** `Hello from Argo CD Demo App! Version: 1.0`.
 
### 3.3 Make the image available to Minikube
 
Minikube has its own container runtime, separate from your host's Docker. There's no registry in this exercise, so load the image directly:
 
```bash
minikube image load flask-app:1.0
minikube image ls | grep flask-app
```
 
**You should see** a line containing `flask-app:1.0`.
 
> Every time you build a new version, run `minikube image load` again.
 
---
 
## Part 4: Kubernetes manifests
 
### 4.1 `k8s-manifests/deployment.yaml`
 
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
          image: flask-app:1.0
          imagePullPolicy: IfNotPresent   # use the image loaded into Minikube
          ports:
            - containerPort: 5000
          readinessProbe:                  # only send traffic once healthy
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:                   # restart if it stops responding
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "500m"
```
 
Notes:
- `replicas: 2` gives high availability.
- `imagePullPolicy: IfNotPresent` is essential here. Without a registry, Kubernetes must use the image you loaded, not try to download one.
- Requests are what the scheduler reserves. Limits are the ceiling before throttling (CPU) or a kill (memory).
### 4.2 `k8s-manifests/service.yaml`
 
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
  type: ClusterIP
```
 
The Service finds pods by the label `app: flask-app` and maps its port 80 to the container's port 5000.
 
### 4.3 `argocd/application.yaml`
 
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: flask-demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: git://HOST_IP/flask-app.git   # HOST_IP is replaced when you apply it
    targetRevision: main
    path: k8s-manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true       # delete cluster resources removed from Git
      selfHeal: true    # revert manual changes made in the cluster
```
 
`HOST_IP` is a placeholder because the address depends on your machine. You'll substitute it in Part 6.
 
### 4.4 `scripts/test-deployment.sh`
 
```bash
#!/usr/bin/env bash
set -u
 
echo "== Argo CD application =="
argocd app get flask-demo --refresh | head -n 12
 
echo; echo "== Deployment =="
kubectl get deployment flask-app
 
echo; echo "== Pods =="
kubectl get pods -l app=flask-app -o wide
 
echo; echo "== Service =="
kubectl get svc flask-app-service
 
echo; echo "== Logs (first pod) =="
POD=$(kubectl get pods -l app=flask-app -o jsonpath='{.items[0].metadata.name}')
kubectl logs "$POD" --tail=10
```
 
Make it executable:
 
```bash
chmod +x ~/projects/argocd-demo/scripts/test-deployment.sh
```
 
---
 
## Part 5: Local Git server
 
Argo CD runs inside the cluster, so it can only reach your repo over the network. `localhost` inside a pod is the pod itself, so we use your machine's IP as seen from the cluster.
 
### 5.1 Create the bare repo, connect it, and push (T1)
 
```bash
mkdir -p ~/git-server
git init --bare -b main ~/git-server/flask-app.git
 
cd ~/projects/argocd-demo
git remote add origin ~/git-server/flask-app.git
git add .
git status --short
git commit -m "Initial application setup"
git push -u origin main
```
 
Check that `venv/` is **not** in the `git status` list (it's ignored), then verify the server has the files:
 
```bash
git --git-dir ~/git-server/flask-app.git ls-tree -r main --name-only
```
 
**You should see** `.gitignore`, `app/app.py`, `app/Dockerfile`, `app/requirements.txt`, `app/.dockerignore`, `argocd/application.yaml`, `k8s-manifests/deployment.yaml`, `k8s-manifests/service.yaml`, `scripts/test-deployment.sh`.
 
> Terminology: `~/projects/argocd-demo` is your **working repo**. `~/git-server/flask-app.git` is the **bare repo** (the "server"). Argo CD only ever sees the bare repo, so always `git push` after committing.
 
### 5.2 Find the IP the cluster uses to reach your machine
 
```bash
export HOST_IP=$(minikube ssh "grep host.minikube.internal /etc/hosts" | awk '{print $1}' | tr -d '\r')
echo "HOST_IP=$HOST_IP"
```
 
Typically `192.168.49.1`. If it's empty (or you use a different cluster tool), use your machine's main IP:
 
```bash
export HOST_IP=$(hostname -I | awk '{print $1}')
echo "HOST_IP=$HOST_IP"
```
 
`export` lasts only for this terminal. Re-run it in any new terminal where you need `$HOST_IP`.
 
### 5.3 Start the Git daemon (T3)
 
```bash
git daemon --reuseaddr \
  --base-path="$HOME/git-server" \
  --export-all \
  --listen=0.0.0.0 --port=9418 \
  --verbose
```
 
Leave it running. It's read-only (no `--enable=receive-pack`) and only exposes what's under `~/git-server/`.
 
### 5.4 Firewall (only if `ufw` is active)
 
```bash
sudo ufw status
# if "active":
sudo ufw allow from 192.168.0.0/16 to any port 9418 proto tcp
sudo ufw allow from 172.16.0.0/12 to any port 9418 proto tcp
```
 
### 5.5 Test reachability from your machine and from inside the cluster (T1)
 
```bash
git ls-remote git://$HOST_IP/flask-app.git
 
kubectl run git-test --rm -it --restart=Never --image=alpine/git -- \
  ls-remote git://$HOST_IP/flask-app.git
```
 
**You should see** `HEAD` and `refs/heads/main` lines from both commands. **Do not continue until the in-cluster test works.** This is exactly what Argo CD's repo-server needs.
 
---
 
## Part 6: Create the Argo CD application
 
Substitute your IP into the manifest and apply it. The file in Git keeps the placeholder:
 
```bash
cd ~/projects/argocd-demo
sed "s/HOST_IP/$HOST_IP/" argocd/application.yaml | kubectl apply -f -
```
 
**You should see:** `application.argoproj.io/flask-demo created`.
 
Because the Application has auto-sync enabled, Argo CD starts deploying right away. Watch it:
 
```bash
argocd app get flask-demo
argocd app wait flask-demo --health --timeout 180
```
 
**You should see** `Sync Status: Synced` and `Health Status: Healthy`. In the UI at https://localhost:8080, open the `flask-demo` card to see the resource tree: Deployment → ReplicaSet → 2 Pods, plus the Service.
 
> If the app shows `Unknown` or a `ComparisonError`, the repo is unreachable. Re-run the in-cluster test from step 5.5 and see [Troubleshooting](#troubleshooting).
 
---
 
## Part 7: Verify the deployment
 
```bash
./scripts/test-deployment.sh
```
 
**You should see:** `2/2` deployment ready, two `Running` pods, the `flask-app-service` (`ClusterIP`), and Gunicorn startup lines in the logs.
 
Reach the app through a port-forward (in the temporary terminal; this blocks while running):
 
```bash
kubectl port-forward svc/flask-app-service 8081:80
```
 
Another terminal, or your browser at http://localhost:8081:
 
```bash
curl localhost:8081/
curl localhost:8081/health
```
 
**You should see** `Hello from Argo CD Demo App! Version: 1.0`. Stop the forward with `Ctrl+C`.
 
---
 
## Part 8: Test self-healing
 
Break the cluster on purpose and watch Argo CD repair it:
 
```bash
kubectl scale deployment flask-app --replicas=1
kubectl get pods -l app=flask-app -w        # Ctrl+C to stop watching
```
 
Argo CD sees that the live state (1 replica) differs from Git (2 replicas) and restores it. Within a few seconds you should see the count go back to **2 pods**. In the UI, the app may briefly flash `OutOfSync` and then return to `Synced`.
 
Another try: delete a pod (`kubectl delete pod <name>`). Kubernetes itself recreates it, which is a different mechanism from Argo CD's self-heal. Self-heal is specifically about *configuration drift* from Git.
 
---
 
## Part 9: Ship version 2.0 through Git
 
The GitOps release flow: change code → build image → make it available → change the manifest in Git → Argo CD rolls it out.
 
**Order matters.** Load the image into Minikube *before* pushing the manifest change. Otherwise Argo CD rolls out a tag the cluster can't find, and pods stall in `ImagePullBackOff`. (In real life, a CI pipeline pushes the image to a registry first.)
 
### 9.1 Change the code (VS Code)
 
Open `app/app.py`, change `VERSION = "1.0"` to `VERSION = "2.0"`, and save. Then open `k8s-manifests/deployment.yaml` and change `image: flask-app:1.0` to `image: flask-app:2.0`. **Don't commit yet.**
 
Terminal equivalent:
 
```bash
cd ~/projects/argocd-demo
sed -i 's/VERSION = "1.0"/VERSION = "2.0"/' app/app.py
sed -i 's/flask-app:1.0/flask-app:2.0/' k8s-manifests/deployment.yaml
git diff
```
 
### 9.2 Build the image and load it into Minikube
 
```bash
docker build -t flask-app:2.0 ./app
minikube image load flask-app:2.0
minikube image ls | grep flask-app
```
 
You should see both `flask-app:1.0` and `flask-app:2.0`.
 
### 9.3 Commit and push
 
**VS Code:** Source Control (`Ctrl+Shift+G`) → message `Update application to version 2.0` → **Commit** → **Sync Changes**.
 
**Terminal:**
 
```bash
git add .
git commit -m "Update application to version 2.0"
git push origin main
```
 
### 9.4 Watch the rollout
 
Argo CD checks Git about every 3 minutes. To see it now:
 
```bash
argocd app get flask-demo --refresh
kubectl rollout status deployment/flask-app
```
 
Verify the new version:
 
```bash
kubectl port-forward svc/flask-app-service 8081:80 &
sleep 2
curl localhost:8081/          # Version: 2.0
kill %1
```
 
**You should see** `Hello from Argo CD Demo App! Version: 2.0`. The readiness probe means old pods stay in service until new ones report healthy, so this is a zero-downtime rolling update.
 
Look at the record Argo CD keeps:
 
```bash
argocd app history flask-demo
```
 
---
 
## Part 10: Roll back through Git
 
With auto-sync on, the GitOps way to roll back is to **revert the commit**. Git stays the source of truth and keeps the audit trail:
 
```bash
cd ~/projects/argocd-demo
git revert HEAD --no-edit
git push origin main
argocd app get flask-demo --refresh
kubectl rollout status deployment/flask-app
```
 
Version 1.0 is back. It works instantly because `flask-app:1.0` is still in Minikube's image cache.
 
> `argocd app rollback` also exists, but it only works when auto-sync is **disabled**, since otherwise Argo CD would immediately re-apply what Git says.
 
### Bonus: see pruning in action
 
Temporarily remove the Service from Git and confirm Argo CD deletes it from the cluster:
 
```bash
git rm k8s-manifests/service.yaml
git commit -m "Remove service (prune test)"
git push origin main
argocd app get flask-demo --refresh
kubectl get svc flask-app-service     # NotFound after the sync
```
 
Restore it:
 
```bash
git revert HEAD --no-edit
git push origin main
argocd app get flask-demo --refresh
kubectl get svc flask-app-service     # back
```
 
---
 
## Success criteria
 
You're done when all of these are true:
 
- [ ] The Flask app runs locally, in Docker, and in Kubernetes
- [ ] `flask-demo` shows **Synced** and **Healthy** in the Argo CD UI
- [ ] Both pods are `Running` and `Ready`, and `curl` returns the app's greeting
- [ ] Manually scaling the Deployment is **reverted** by Argo CD (self-heal)
- [ ] Pushing a change to Git (v2.0) **updates the cluster automatically**
- [ ] Reverting the commit in Git **rolls the app back**
- [ ] You can explain why the image had to be loaded into Minikube *before* the manifest change was pushed
---
 
## Troubleshooting
 
### `permission denied while trying to connect to the Docker daemon socket`
 
Your user isn't in the `docker` group yet, or the session hasn't picked it up:
 
```bash
sudo usermod -aG docker $USER
# then log out and back in (or reboot). Temporary: newgrp docker
```
 
Avoid `chmod 666 /var/run/docker.sock`. It makes the socket writable by every user on the machine.
 
### `ensurepip is not available` when creating the venv
 
```bash
sudo apt install -y python3-venv
```
 
### Local run fails with `ImportError: cannot import name 'url_quote' from 'werkzeug.urls'`
 
You're using an old Flask pin. Use the versions in Part 2.2 (`flask==3.0.3`), then `pip install -r requirements.txt` again.
 
### Pods stuck in `ErrImagePull` / `ImagePullBackOff`
 
The cluster can't find the image:
 
```bash
kubectl describe pod -l app=flask-app | grep -A3 -i "events\|failed"
minikube image ls | grep flask-app
```
 
- Image not listed → `minikube image load flask-app:<tag>`.
- Tag in `deployment.yaml` differs from the loaded tag → fix one to match.
- `imagePullPolicy` missing or `Always` → set `IfNotPresent`.
- You ran `minikube delete` → images are gone, so rebuild and load again.
### Pods in `CrashLoopBackOff` or not `Ready`
 
```bash
kubectl logs -l app=flask-app --tail=30
kubectl describe pod -l app=flask-app
```
 
Typical causes: a Python error (check logs), or the probe path/port doesn't match the app (`/health` on 5000).
 
### App is `Unknown` / `ComparisonError` / "repository not accessible"
 
- Is `git daemon` still running in T3?
- Did you replace `HOST_IP`? Check: `kubectl get application flask-demo -n argocd -o jsonpath='{.spec.source.repoURL}'`. It must show a real IP, not `HOST_IP`, `localhost`, or `127.0.0.1`.
- Does the in-cluster test in step 5.5 pass? If not, check `sudo ufw status` or try your LAN IP.
- Fix the URL on the existing app:
```bash
  argocd app set flask-demo --repo git://<CORRECT_IP>/flask-app.git
```
 
- Look at repo-server logs: `kubectl logs -n argocd deploy/argocd-repo-server --tail=30`
### `git push` says `src refspec main does not match any`
 
Your branch is named `master` or you haven't committed yet. Check with `git branch` and `git log --oneline`. Rename with `git branch -M main`.
 
### App is `OutOfSync` after a push
 
- You committed but didn't push. Argo CD only sees the bare repo.
- Argo CD hasn't polled yet. Run `argocd app get flask-demo --refresh`.
### `argocd` commands: `connection refused` / `context deadline exceeded`
 
The port-forward in T2 stopped. Restart it (step 1.4) and log in again.
 
### `fatal: unable to create socket: Address already in use` (git daemon)
 
An old daemon is still running: `pkill -f "git daemon"; pkill -f git-daemon`, then start it again.
 
### Disk full or Docker acting up
 
```bash
df -h
docker system prune -af      # removes unused images, containers, and build cache
```
 
After pruning, rebuild and `minikube image load` anything you still need.
 
---
 
## Clean up
 
```bash
# Delete the app and everything it deployed
argocd app delete flask-demo --yes
 
# Stop git daemon (Ctrl+C in T3) and the Argo CD port-forward (Ctrl+C in T2)
 
# Optional: remove firewall rules you added
sudo ufw status numbered && sudo ufw delete <number>
 
# Optional: remove local files and images
rm -rf ~/projects/argocd-demo ~/git-server
docker rmi flask-app:1.0 flask-app:2.0
minikube image rm flask-app:1.0 flask-app:2.0
 
# Optional: stop or delete the cluster
minikube stop          # keep it for later
# minikube delete      # remove it completely
```
 
---
 
## Next steps
 
1. **Kustomize overlays:** add `base/` plus `overlays/dev` and `overlays/prod` and point separate Argo CD apps at each.
2. **Real registry and CI:** build and push the image from a pipeline (GitHub Actions, GitLab CI), then have CI commit the new tag to Git.
3. **Config and secrets:** ConfigMaps for settings; Sealed Secrets or External Secrets for sensitive values.
4. **Better health checks and scaling:** a `HorizontalPodAutoscaler`, resource tuning, and pod security settings (non-root user).
5. **Argo CD features:** ApplicationSets, sync waves, resource hooks, notifications, and SSO/RBAC.
6. **Replace the local Git server** with GitHub, GitLab, or Gitea over HTTPS/SSH for anything shared.
 