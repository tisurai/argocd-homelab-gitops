# Part 1: GitOps on Your Homelab — Getting Started with ArgoCD

> **Series:** Securing Your Homelab Kubernetes Cluster
> **Part 1 of 2** — Installing ArgoCD and deploying your first app the GitOps way
> **Part 2** — Never commit secrets to Git again with Sealed Secrets

---

## The Problem with "Just Apply It"

If you run a Kubernetes homelab, you probably know this workflow:

1. Make a change to a manifest
2. `kubectl apply -f deployment.yaml`
3. Hope you remember what you changed three weeks from now

It works — until it doesn't. You rebuild your cluster, lose your terminal history, and spend an hour reconstructing what was deployed and why. Or worse, a colleague (or future you) applies an old version of a file and quietly breaks something.

There is a better way. It's called **GitOps**, and once you try it, you won't go back.

---

## What is GitOps?

GitOps is a pattern where **Git is the single source of truth** for your cluster state. Instead of running `kubectl apply` by hand, you:

1. Push a change to a Git repository
2. An automated agent detects the change
3. The agent applies it to the cluster

Your cluster always reflects what's in Git. No drift, no mystery deployments, full history.

**ArgoCD** is the most popular GitOps tool for Kubernetes. It watches your Git repo and continuously reconciles the cluster state to match it.

---

## What You'll Build

By the end of this post you will have:

- ArgoCD running in your cluster
- A Git repository with a simple application manifest
- ArgoCD automatically deploying changes when you push to Git

---

## Prerequisites

- A running Kubernetes cluster (k3s, minikube, kind — any will do)
- `kubectl` configured and pointing at your cluster
- `helm` v3 installed
- A Git repository (GitHub, GitLab, Gitea — any)
- Basic familiarity with Kubernetes deployments and services

---

## Step 1 — Install ArgoCD

ArgoCD installs into its own namespace. Two commands and you're done.

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for all pods to come up:

```bash
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=120s
```

You should see output like:

```
pod/argocd-application-controller-0 condition met
pod/argocd-server-xxxxxxxxx condition met
...
```

### Access the ArgoCD UI

By default ArgoCD is only accessible inside the cluster. Port-forward to access it locally:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080` in your browser (accept the self-signed cert warning).

### Get the initial admin password

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 --decode && echo
```

Log in with username `admin` and the password from the command above.

> **Tip:** Change the default password immediately under **User Info → Update Password** in the UI.

---

## Step 2 — Create Your Application Repository

Create a new Git repository (call it something like `homelab-apps`). Inside it, create this folder structure:

```text
argocd-homelab-gitops/
└── demo-app/
    ├── namespace.yaml
    ├── deployment.yaml
    └── service.yaml
```

### namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
```

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app
  namespace: demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo-app
  template:
    metadata:
      labels:
        app: demo-app
    spec:
      containers:
        - name: demo-app
          image: nginx:alpine
          ports:
            - containerPort: 80
```

### service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-app
  namespace: demo
spec:
  selector:
    app: demo-app
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
  type: NodePort
```

Commit and push these files to your repository.

---

## Step 3 — Connect ArgoCD to Your Repository

If your repository is **public**, skip this step. ArgoCD can read it without credentials.

For a **private repository**, register it with ArgoCD:

```bash
argocd repo add https://github.com/tisurai/argocd-homelab-gitops.git \
  --username your-username \
  --password your-token
```

> Use a personal access token (PAT), not your account password. On GitHub, generate one under **Settings → Developer Settings → Personal Access Tokens**.

---

## Step 4 — Create an ArgoCD Application

An ArgoCD `Application` is a resource that tells ArgoCD:

- **Where** to find the manifests (your Git repo + path)
- **Where** to deploy them (your cluster + namespace)
- **How** to keep them in sync

Create a file called `argocd-application.yaml` — you can keep this in the same repo or a separate one:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: demo-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/tisurai/argocd-homelab-gitops.git
    targetRevision: main
    path: demo-app
  destination:
    server: https://kubernetes.default.svc
    namespace: demo
  syncPolicy:
    automated:
      prune: true      # Remove resources deleted from Git
      selfHeal: true   # Revert manual changes made to the cluster
    syncOptions:
      - CreateNamespace=true
```

Apply it:

```bash
kubectl apply -f argocd-application.yaml
```

---

## Step 5 — Watch the Magic

Open the ArgoCD UI. You should see the `demo-app` application appear and immediately start syncing.

Within a minute or two, it transitions to **Healthy** and **Synced**.

![ArgoCD dashboard showing applications in Healthy and Synced state](images/argocd-dashboard.png)

Verify from the terminal:

```bash
kubectl get pods -n demo
kubectl get svc -n demo
```

You should see the nginx pod running and the service on NodePort 30080.

---

## The GitOps Feedback Loop

Now try the loop that makes GitOps addictive:

1. Open `deployment.yaml` in your repo
2. Change `replicas: 1` to `replicas: 2`
3. Commit and push
4. Watch ArgoCD detect the change and scale the deployment — no `kubectl` required

```bash
# Watch in real time
kubectl get pods -n demo -w
```

You'll see a second pod come up automatically. This is GitOps in action.

---

## What ArgoCD Buys You

| Before GitOps | After GitOps |
| ------------- | ------------ |
| Run `kubectl apply` by hand | Push to Git, ArgoCD does the rest |
| Cluster state lives in your terminal history | Cluster state lives in Git, with full commit history |
| Drift between what's in Git and the cluster | ArgoCD continuously reconciles and alerts on drift |
| Rebuild means reconstructing everything | Rebuild means `kubectl apply -f argocd-application.yaml` |

---

## What's Next

You now have a fully working GitOps pipeline. But there's a problem lurking.

What about **secrets**? Database passwords, API keys, TLS certificates? You can't commit those to Git. But if they're not in Git, they're not managed by ArgoCD — and you're back to running manual `kubectl` commands for the most sensitive parts of your cluster.

In **Part 2**, I'll show you how to solve this with **Sealed Secrets**: a tool that lets you encrypt your secrets so they're safe to commit to Git, while ArgoCD handles deploying them just like any other manifest.

---

*Found this useful? Follow along for Part 2 — I'll show you how to encrypt Kubernetes secrets and commit them safely to Git using Sealed Secrets.*

*What GitOps tools are you using in your homelab? Drop a comment below 👇*
