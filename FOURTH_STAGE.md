# Fourth Stage — Full-Stack App: Gitea → Jenkins → Nexus → Kubernetes

> **Goal:** Deploy a full-stack application (Frontend + Backend + MongoDB) using the complete
> DevOps CI/CD pipeline: push code to Gitea, build Docker images via Jenkins, push to Nexus
> registry, and deploy to the Kubernetes cluster.

---

## Architecture Overview

```
CI/CD Pipeline Flow:

  Developer       Gitea            Jenkins          Nexus           Kubernetes
  (git push) ───▶ (Container)  ───▶ (K8s Pod)   ───▶ (Container) ───▶ (Cluster)
                  DevOps:3000       Worker:32000     DevOps:8082     Workers

Kubernetes Deployment (namespace: fullstack):

  ┌─────────────────────────────────────────────────────────┐
  │                                                         │
  │  ┌──────────┐     ┌──────────┐     ┌──────────┐        │
  │  │ Frontend │────▶│ Backend  │────▶│ MongoDB  │        │
  │  │ (Nginx)  │     │(Express) │     │  (DB)    │        │
  │  │ :30090   │     │ :5000    │     │ :27017   │        │
  │  │ NodePort │     │ClusterIP │     │ClusterIP │        │
  │  │ 2 replic │     │ 2 replic │     │ 1 replic │        │
  │  └──────────┘     └──────────┘     └────┬─────┘        │
  │                                         │ NFS PV       │
  └─────────────────────────────────────────┘              │
                                                            │
  DevOps VM (192.168.56.20):                                │
  ┌──────────┐  ┌──────────┐                                │
  │  Gitea   │  │  Nexus   │  ◀──── docker push ◀── Jenkins│
  │  :3000   │  │  :8082   │                                │
  └──────────┘  └──────────┘                                │
```

---

## Prerequisites

Before starting this stage, make sure:

- [x] **Third Stage** is complete (hello-devops app deployed)
- [x] Kubernetes cluster: all 3 nodes **Ready** (`kubectl get nodes`)
- [x] NFS server running on k8s-master
- [x] Nexus Docker registry configured and tested (`docker login 192.168.56.20:8082`)
- [x] Jenkins running as K8s pod (`http://192.168.56.11:32000`)
- [x] Jenkins credentials `nexus-docker-credentials` configured

---

## Part 1: Set Up NFS for MongoDB

MongoDB needs persistent storage. We create an NFS directory on k8s-master.

### Step 1: Run the MongoDB NFS Playbook

From the **DevOps machine**:

```bash
vagrant ssh devops

cd /home/vagrant/ansible
# Or sync first: sync-ansible

ansible-playbook -i inventory/hosts.ini playbooks/setup-nfs-mongodb.yml
```

Expected output:
```
TASK [Display NFS exports] ****************************************************
ok: [k8s-master] => {
    "msg": "NFS exports configured on k8s-master:\n/srv/nfs/jenkins ...\n/srv/nfs/data ...\n/srv/nfs/mongodb  192.168.56.0/24\n"
}
```

### Step 2: Verify NFS Export

```bash
ssh vagrant@k8s-master "showmount -e localhost"
```

You should see `/srv/nfs/mongodb` in the list.

✅ **MongoDB NFS storage is ready!**

---

## Part 2: Set Up Gitea and Create Repository

Gitea runs as a Docker container on the DevOps VM.

### Step 1: Install Gitea (if not already installed)

```bash
# On DevOps VM
cd /home/vagrant/ansible
ansible-playbook -i inventory/hosts.ini playbooks/install-gitea.yml
```

### Step 2: Verify Gitea is Running

```bash
docker ps | grep gitea
```

Expected:
```
xxxx  gitea/gitea:1.21.4  ...  0.0.0.0:3000->3000/tcp, 0.0.0.0:2222->22/tcp  gitea
```

### Step 3: Access Gitea Web UI

Open your browser:

```
http://192.168.56.20:3000
```

**First-time setup:** If this is your first access, Gitea shows a setup page:
1. **Database Type:** SQLite3 (default, keep it)
2. **Site Title:** `DevOps Gitea`
3. **Server Domain:** `192.168.56.20`
4. **Gitea Base URL:** `http://192.168.56.20:3000/`
5. Click **Install Gitea**

### Step 4: Register a Gitea User

1. Click **Register** (top-right)
2. Fill in:
   - **Username:** `devops`
   - **Email:** `devops@example.com`
   - **Password:** `devops123`
3. Click **Register Account**

> **Note:** The first registered user becomes the admin.

### Step 5: Create the Repository

1. Click **+** (top-right) → **New Repository**
2. Configure:
   - **Repository Name:** `fullstack-app`
   - **Visibility:** Private (or Public)
   - **Initialize Repository:** ❌ uncheck (we will push existing code)
3. Click **Create Repository**

The repo URL will be: `http://192.168.56.20:3000/devops/fullstack-app.git`

✅ **Gitea repository is ready!**

---

## Part 3: Push Application Code to Gitea

### Step 1: Initialize Git and Push

From the **DevOps machine**:

```bash
cd /vagrant/fullstack-app

# Configure git
git init
git config user.name "devops"
git config user.email "devops@example.com"

# Add all files
git add .
git commit -m "Initial commit: Full-stack Task Manager app"

# Add Gitea remote and push
git remote add origin http://192.168.56.20:3000/devops/fullstack-app.git
git push -u origin master
```

When prompted, enter Gitea credentials:
- **Username:** `devops`
- **Password:** `devops123`

### Step 2: Verify in Gitea UI

Open `http://192.168.56.20:3000/devops/fullstack-app` in your browser.

You should see all the files:
```
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── frontend/
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   ├── nginx.conf
│   ├── Dockerfile
│   └── .dockerignore
└── docker-compose.yml
```

✅ **Code is in Gitea!**

---

## Part 4: Manual Docker Build & Push to Nexus (Verification)

Before automating with Jenkins, let's verify the Docker build and Nexus push work manually.

### Step 1: Build Backend Image

```bash
# On DevOps VM
cd /vagrant/fullstack-app/backend

# Build
docker build -t 192.168.56.20:8082/fullstack-backend:v1 .
docker tag 192.168.56.20:8082/fullstack-backend:v1 192.168.56.20:8082/fullstack-backend:latest
```

### Step 2: Build Frontend Image

```bash
cd /vagrant/fullstack-app/frontend

# Build
docker build -t 192.168.56.20:8082/fullstack-frontend:v1 .
docker tag 192.168.56.20:8082/fullstack-frontend:v1 192.168.56.20:8082/fullstack-frontend:latest
```

### Step 3: Push Both Images to Nexus

```bash
# Login to Nexus
docker login 192.168.56.20:8082 -u admin -p admin123

# Push backend
docker push 192.168.56.20:8082/fullstack-backend:v1
docker push 192.168.56.20:8082/fullstack-backend:latest

# Push frontend
docker push 192.168.56.20:8082/fullstack-frontend:v1
docker push 192.168.56.20:8082/fullstack-frontend:latest
```

### Step 4: Verify in Nexus UI

1. Open `http://192.168.56.20:8081` → Login
2. Click **Browse** → **docker-hosted**
3. You should see both `fullstack-backend` and `fullstack-frontend`

✅ **Docker images are in Nexus!**

---

## Part 5: Manual Kubernetes Deployment (Verification)

=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=**=*=*=*=*=**=*=*=*====*=**=*=*=

### Step 1: Create Namespace and Registry Secret

```bash
# On DevOps VM
kubectl apply -f /vagrant/kubernetes/fullstack/namespace.yml

# Create Nexus registry secret in fullstack namespace
kubectl create secret docker-registry nexus-registry-secret \
    --docker-server=192.168.56.20:8082 \
    --docker-username=admin \
    --docker-password=admin123 \
    --docker-email=admin@example.com \
    -n fullstack
```

### Step 2: Deploy MongoDB

```bash
kubectl apply -f /vagrant/kubernetes/fullstack/mongodb-nfs-pv-pvc.yml
kubectl apply -f /vagrant/kubernetes/fullstack/mongodb-deployment.yml
kubectl apply -f /vagrant/kubernetes/fullstack/mongodb-service.yml

# Wait for MongoDB to be ready
kubectl get pods -n fullstack -l app=mongodb -w
```

Wait until MongoDB shows `1/1 Running`.

### Step 3: Deploy Backend

```bash
kubectl apply -f /vagrant/kubernetes/fullstack/backend-deployment.yml
kubectl apply -f /vagrant/kubernetes/fullstack/backend-service.yml

# Watch pods
kubectl get pods -n fullstack -l app=backend -w
```

Wait until both backend pods show `1/1 Running`.

### Step 4: Deploy Frontend

```bash
kubectl apply -f /vagrant/kubernetes/fullstack/frontend-deployment.yml
kubectl apply -f /vagrant/kubernetes/fullstack/frontend-service.yml

# Watch pods
kubectl get pods -n fullstack -l app=frontend -w
```

### Step 5: Verify All Pods Running

```bash
kubectl get all -n fullstack
```

Expected output:
```
NAME                           READY   STATUS    RESTARTS   AGE
pod/mongodb-xxxxx              1/1     Running   0          2m
pod/backend-xxxxx-abc12        1/1     Running   0          90s
pod/backend-xxxxx-def34        1/1     Running   0          90s
pod/frontend-xxxxx-ghi56       1/1     Running   0          60s
pod/frontend-xxxxx-jkl78       1/1     Running   0          60s

NAME                        TYPE        CLUSTER-IP      PORT(S)
service/mongodb-service     ClusterIP   10.x.x.x        27017/TCP
service/backend-service     ClusterIP   10.x.x.x        5000/TCP
service/frontend-service    NodePort    10.x.x.x        80:30090/TCP
```

### Step 6: Test the Application

#### From DevOps machine:

```bash
# Test frontend
curl http://192.168.56.11:30090

# Test API through frontend proxy
curl http://192.168.56.11:30090/api/tasks

# Test health
curl http://192.168.56.11:30090/health
```

#### From your Windows browser:

Open: `http://192.168.56.11:30090`

You should see the **Task Manager** web application with a dark-themed UI.

Try:
1. **Create a task** — fill in the form and click "Add Task"
2. **Edit a task** — click the edit button on a task
3. **Delete a task** — click the delete button
4. **Filter tasks** — use the filter buttons (All/Pending/In Progress/Completed)

✅ **Full-stack application is running on Kubernetes!**

---

## Part 6: Automated Deployment via Jenkins Pipeline

### Step 1: Add Gitea Credentials to Jenkins

1. Open Jenkins: `http://192.168.56.11:32000`
2. Go to **Manage Jenkins** → **Credentials** → **Global**
3. Click **Add Credentials**:
   - **Kind:** `Username with password`
   - **Username:** `devops`
   - **Password:** `devops123`
   - **ID:** `gitea-credentials`
   - **Description:** `Gitea Repository Credentials`
4. Click **Create**

### Step 2: Create the Pipeline Job

1. Click **+ New Item**
2. Name: `fullstack-pipeline`
3. Select **Pipeline**
4. Click **OK**
5. Under **Pipeline**:
   - **Definition:** `Pipeline script from SCM`
   - **SCM:** `Git`
   - **Repository URL:** `http://192.168.56.20:3000/devops/fullstack-app.git`
   - **Credentials:** Select `gitea-credentials`
   - **Branch Specifier:** `*/master`
   - **Script Path:** `jenkins/Jenkinsfile.fullstack`
6. Click **Save**

> **Important:** The Jenkinsfile.fullstack path is relative to the **root of the Gitea repository**.
> Since we only pushed the `fullstack-app/` directory to Gitea, you need to either:
>
> **Option A:** Push the entire project to Gitea (recommended):
> ```bash
> cd /vagrant
> git init
> git add fullstack-app/ kubernetes/ jenkins/
> git commit -m "Full project with pipeline"
> git remote add origin http://192.168.56.20:3000/devops/fullstack-app.git
> git push -u origin master --force
> ```
>
> **Option B:** Use **Pipeline script** instead of SCM, and paste the Jenkinsfile content directly.

### Step 3: Run the Pipeline

1. Click **Build Now**
2. Watch the pipeline execute by clicking the build number → **Console Output**

Pipeline stages:

| # | Stage | What it does |
|---|---|---|
| 1 | **Checkout** | Pulls code from Gitea |
| 2 | **Docker Ready** | Waits for DinD sidecar |
| 3 | **Build Backend** | `docker build` for backend |
| 4 | **Build Frontend** | `docker build` for frontend |
| 5 | **Push to Nexus** | Pushes both images to Nexus registry |
| 6 | **Deploy to K8s** | Applies all K8s manifests, waits for rollout |

Expected: All stages **green** ✅

### Step 4: Verify After Pipeline

```bash
# Check pods
kubectl get pods -n fullstack

# Test the app
curl http://192.168.56.11:30090

# Check images used
kubectl describe deployment backend -n fullstack | grep Image
kubectl describe deployment frontend -n fullstack | grep Image
```

✅ **Automated CI/CD pipeline is working!**

---

## Part 7: Test the Full Pipeline (End-to-End)

### Make a Code Change and Re-deploy

1. **Edit the backend** on DevOps VM:
   ```bash
   cd /vagrant/fullstack-app/backend
   sed -i "s/Full-Stack Task Manager/Full-Stack Task Manager v2/" server.js
   ```

2. **Push to Gitea:**
   ```bash
   cd /vagrant
   git add .
   git commit -m "Update to v2"
   git push origin master
   ```

3. **Trigger Jenkins:** Click **Build Now** in Jenkins (or set up a webhook)

4. **Verify:**
   ```bash
   curl http://192.168.56.11:30090/api/info
   # Should show "Full-Stack Task Manager v2"
   ```

---

## Part 8: Complete Verification Checklist

```bash
# ✅ 1. Kubernetes cluster healthy
kubectl get nodes
# 3 nodes, all Ready

# ✅ 2. NFS MongoDB directory exists
ssh vagrant@k8s-master "ls -la /srv/nfs/mongodb"

# ✅ 3. Gitea is running
curl -s -o /dev/null -w "%{http_code}" http://192.168.56.20:3000
# 200

# ✅ 4. Gitea repository has code
# Check in browser: http://192.168.56.20:3000/devops/fullstack-app

# ✅ 5. Nexus has both images
# Check in browser: http://192.168.56.20:8081 → Browse → docker-hosted

# ✅ 6. All pods running in fullstack namespace
kubectl get pods -n fullstack
# mongodb (1), backend (2), frontend (2) — all Running

# ✅ 7. Services configured correctly
kubectl get svc -n fullstack
# frontend-service NodePort :30090
# backend-service  ClusterIP :5000
# mongodb-service  ClusterIP :27017

# ✅ 8. Application accessible
curl http://192.168.56.11:30090
# HTML response (Task Manager UI)

# ✅ 9. API working
curl http://192.168.56.11:30090/api/tasks
# JSON response (task list)

# ✅ 10. Jenkins pipeline passed
# Check Jenkins UI → fullstack-pipeline → last build is GREEN
```

---

## Troubleshooting

### Gitea Issues

| Problem | Solution |
|---|---|
| Can't access Gitea UI | Check container: `docker ps \| grep gitea` — restart: `docker restart gitea` |
| `git push` fails | Verify URL: `http://192.168.56.20:3000/devops/fullstack-app.git` and credentials |
| Gitea setup page keeps showing | Complete the initial setup form, or check `/srv/gitea` directory |

### Docker Build Issues

| Problem | Solution |
|---|---|
| `npm ci` fails in backend build | Check `package.json` is valid, try `docker build --no-cache` |
| Frontend Dockerfile fails | Verify all files (index.html, styles.css, app.js, nginx.conf) exist |

### Nexus Issues

| Problem | Solution |
|---|---|
| `docker push` fails | Check: `docker login 192.168.56.20:8082` — verify Docker hosted repo on port 8082 |
| Images not appearing in Nexus | Refresh Nexus UI, check repository name is `docker-hosted` |

### Kubernetes Issues

| Problem | Solution |
|---|---|
| MongoDB pod `Pending` | Check PV/PVC: `kubectl get pv,pvc -n fullstack` — verify NFS export |
| Backend `CrashLoopBackOff` | Check logs: `kubectl logs -n fullstack -l app=backend` — usually MongoDB connection |
| Frontend `ImagePullBackOff` | Check secret: `kubectl get secrets -n fullstack` — re-run `configure-insecure-registry.yml` |
| Frontend shows but no tasks | Check backend-service: `kubectl get svc -n fullstack` — check nginx.conf proxy |
| API returns 502 Bad Gateway | Backend not running — check: `kubectl get pods -n fullstack -l app=backend` |

### Jenkins Pipeline Issues

| Problem | Solution |
|---|---|
| SCM checkout fails | Verify Gitea URL and credentials ID in Jenkins |
| Docker build fails | Check DinD sidecar: `kubectl logs -n jenkins -l app=jenkins -c dind` |
| kubectl fails | Verify kubeconfig: `kubectl exec -n jenkins <pod> -c jenkins -- cat /var/jenkins_home/.kube/config` |
| Rollout timeout | Check pod events: `kubectl describe pod -n fullstack -l app=<name>` |

---

## Summary of Services & Credentials

| Service | Type | URL/Access | Credentials |
|---|---|---|---|
| **Gitea** | Docker container | `http://192.168.56.20:3000` | `devops` / `devops123` |
| **Nexus UI** | Docker container | `http://192.168.56.20:8081` | `admin` / `admin123` |
| **Nexus Registry** | Docker container | `192.168.56.20:8082` | `admin` / `admin123` |
| **Jenkins** | K8s pod | `http://192.168.56.11:32000` | `admin` / `admin123` |
| **Task Manager** | K8s pods | `http://192.168.56.11:30090` | N/A |
| **MongoDB** | K8s pod | Internal (27017) | N/A |

---

## Project Structure (New Files)

```
DevOps-Kubernetes-Cluster/
├── fullstack-app/                    ← NEW: Full-stack application
│   ├── backend/
│   │   ├── server.js                 # Express.js REST API
│   │   ├── package.json              # Node.js dependencies
│   │   ├── Dockerfile                # Backend Docker image
│   │   └── .dockerignore
│   ├── frontend/
│   │   ├── index.html                # Task Manager UI
│   │   ├── styles.css                # Dark-themed styles
│   │   ├── app.js                    # Frontend JavaScript
│   │   ├── nginx.conf                # Nginx reverse proxy config
│   │   ├── Dockerfile                # Frontend Docker image
│   │   └── .dockerignore
│   └── docker-compose.yml            # Local dev/testing
├── kubernetes/
│   └── fullstack/                    ← NEW: K8s manifests
│       ├── namespace.yml
│       ├── mongodb-nfs-pv-pvc.yml
│       ├── mongodb-deployment.yml
│       ├── mongodb-service.yml
│       ├── backend-deployment.yml
│       ├── backend-service.yml
│       ├── frontend-deployment.yml
│       └── frontend-service.yml
├── jenkins/
│   ├── Jenkinsfile                   # Existing (hello-devops)
│   └── Jenkinsfile.fullstack         ← NEW: Full-stack pipeline
├── ansible/playbooks/
│   └── setup-nfs-mongodb.yml         ← NEW: MongoDB NFS setup
└── FOURTH_STAGE.md                   ← NEW: This guide
```
