# Part 2: Never Commit Secrets to Git Again — Sealed Secrets + ArgoCD

> **Series:** Securing Your Homelab Kubernetes Cluster
> **Part 1** — Installing ArgoCD and deploying your first app the GitOps way
> **Part 2 of 2** — Encrypting Kubernetes secrets with Sealed Secrets

---

## The GitOps Secret Problem

In Part 1, we set up ArgoCD and deployed an application the GitOps way — push to Git, ArgoCD handles the rest. Clean, reproducible, satisfying.

But then reality kicks in. Your app needs a database password. Or an API key. Or a TLS certificate. And now you're stuck.

You have two bad options:

- **Commit the secret to Git** — simple, but anyone with repo access (or who finds your public repo) can read your credentials in plain text
- **Manage secrets manually with `kubectl apply`** — works, but now your secrets live outside GitOps, breaking the "Git is the source of truth" promise

There's a third option: **Sealed Secrets**.

---

## How Sealed Secrets Works

Sealed Secrets solves this with asymmetric encryption:

```text
Your secret (plain text)
        │
        ▼  kubeseal encrypts with the controller's PUBLIC key
SealedSecret (encrypted YAML) ──► safe to commit to Git
        │
        ▼  Controller decrypts with its PRIVATE key (never leaves the cluster)
Plain Kubernetes Secret (lives only inside the cluster)
```

The encrypted `SealedSecret` is meaningless without the controller's private key. Commit it to a public repo — it doesn't matter. Only your cluster can decrypt it.

---

## What You'll Build

Continuing from Part 1, you will:

- Install the Sealed Secrets controller into your cluster
- Install the `kubeseal` CLI on your machine
- Add a secret to the demo app from Part 1
- Seal it and commit it to Git
- Watch ArgoCD deploy it automatically

---

## Prerequisites

- Everything from Part 1 (ArgoCD running, `demo-app` deployed)
- `helm` v3
- `kubectl` configured

---

## Step 1 — Install the Sealed Secrets Controller

The controller runs inside your cluster. It holds the private key and decrypts `SealedSecret` resources into plain Kubernetes `Secrets`.

Install it via Helm:

```bash
helm repo add sealed-secrets https://bitnami-labs.github.io/sealed-secrets
helm repo update

helm upgrade --install sealed-secrets sealed-secrets/sealed-secrets \
  --namespace kube-system \
  --set fullnameOverride=sealed-secrets-controller \
  --wait
```

Verify it's running:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=sealed-secrets
```

```
NAME                                         READY   STATUS    RESTARTS   AGE
sealed-secrets-controller-6d5b587788-abc12   1/1     Running   0          30s
```

---

## Step 2 — Install the kubeseal CLI

`kubeseal` is the client-side tool that encrypts your secrets. It talks to the controller to fetch the public key.

**Linux (amd64):**

```bash
KUBESEAL_VERSION="0.27.1"
curl -sL "https://github.com/bitnami-labs/sealed-secrets/releases/download/v${KUBESEAL_VERSION}/kubeseal-${KUBESEAL_VERSION}-linux-amd64.tar.gz" \
  | tar -xz kubeseal
sudo install -m 755 kubeseal /usr/local/bin/kubeseal
```

**macOS:**

```bash
brew install kubeseal
```

Verify:

```bash
kubeseal --version
```

---

## Step 3 — Back Up the Controller's Private Key

This is the most important step and the one most people skip.

The controller generates a private key when it starts. If you lose it (e.g. cluster rebuild), **you cannot decrypt any of your sealed secrets**. Back it up now.

```bash
kubectl get secret \
  -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key=active \
  -o yaml > sealed-secrets-master-key-BACKUP.yaml
```

Store this file somewhere safe: a password manager, an encrypted USB drive, an offline backup. **Do not commit it to Git.**

---

## Step 4 — Add a Secret to the Demo App

Let's upgrade the `demo-app` from Part 1 to read an API key from a Kubernetes Secret.

Update `demo-app/deployment.yaml` in your repo:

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
          env:
            - name: APP_API_KEY
              valueFrom:
                secretKeyRef:
                  name: demo-app-secret
                  key: api-key
```

The app now expects a Secret called `demo-app-secret` with a key `api-key`. Without it, the pod won't start.

---

## Step 5 — Create and Seal the Secret

### 5a. Create the plain secret manifest (locally only — never commit this)

```bash
kubectl create secret generic demo-app-secret \
  --namespace demo \
  --from-literal=api-key="my-super-secret-api-key-12345" \
  --dry-run=client \
  -o yaml > demo-app-secret.yaml
```

The `--dry-run=client` flag generates the YAML without applying it to the cluster. The file looks like this:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: demo-app-secret
  namespace: demo
type: Opaque
data:
  api-key: bXktc3VwZXItc2VjcmV0LWFwaS1rZXktMTIzNDU=  # base64, not encrypted!
```

> This is just base64 — **not** encrypted. Anyone can decode it with `echo "bXktc..." | base64 -d`. Do not commit this file.

### 5b. Seal it

```bash
kubeseal \
  --controller-name=sealed-secrets-controller \
  --controller-namespace=kube-system \
  --format=yaml \
  < demo-app-secret.yaml \
  > demo-app/demo-app-secret-sealed.yaml
```

The output looks like this:

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: demo-app-secret
  namespace: demo
spec:
  encryptedData:
    api-key: AgBy3i4OJSWK+PiTySYZZA9rO43cGDEq...  # truly encrypted
  template:
    metadata:
      name: demo-app-secret
      namespace: demo
    type: Opaque
```

This is truly encrypted. Commit it freely.

### 5c. Gitignore the plain secret

Add this to your `.gitignore`:

```gitignore
demo-app-secret.yaml
```

---

## Step 6 — Commit and Push

```bash
git add demo-app/deployment.yaml demo-app/demo-app-secret-sealed.yaml .gitignore
git commit -m "feat: add sealed secret for demo-app API key"
git push
```

---

## Step 7 — Watch ArgoCD Deploy It

ArgoCD detects the new commit within a few minutes and syncs:

1. It applies `demo-app-secret-sealed.yaml` → the Sealed Secrets controller decrypts it → a plain `Secret` named `demo-app-secret` appears in the `demo` namespace
2. It applies the updated `deployment.yaml` → the pod starts, reads `APP_API_KEY` from the secret

Verify:

```bash
# Secret was created by the controller
kubectl get secret demo-app-secret -n demo

# Pod is running
kubectl get pods -n demo

# Confirm the env var is injected (value will be redacted)
kubectl exec -n demo deploy/demo-app -- env | grep APP_API_KEY
```

---

## Rotating a Secret

When you need to update a secret value (rotating an API key, changing a password), re-seal and push:

```bash
# Update the plain secret with the new value
kubectl create secret generic demo-app-secret \
  --namespace demo \
  --from-literal=api-key="my-new-rotated-api-key-67890" \
  --dry-run=client -o yaml \
  | kubeseal \
      --controller-name=sealed-secrets-controller \
      --controller-namespace=kube-system \
      --format=yaml > demo-app/demo-app-secret-sealed.yaml

git add demo-app/demo-app-secret-sealed.yaml
git commit -m "rotate demo-app API key"
git push
```

ArgoCD picks up the change, the controller decrypts the new sealed secret, and the plain `Secret` in the cluster is updated. No manual `kubectl` required.

---

## Recovering After a Cluster Rebuild

This is where your backup pays off. Before applying any `SealedSecret` manifests, restore the private key:

```bash
kubectl apply -f sealed-secrets-master-key-BACKUP.yaml
kubectl rollout restart deployment sealed-secrets-controller -n kube-system
```

Then point ArgoCD at your repo and let it sync everything back. Your encrypted secrets in Git are decrypted just as before.

---

## The Complete GitOps + Sealed Secrets Workflow

```text
┌─────────────────────────────────────────────────────┐
│                  Developer Workflow                  │
│                                                      │
│  1. Create plain secret (locally, never committed)   │
│  2. kubeseal → encrypted SealedSecret YAML           │
│  3. git commit + push                                │
│  4. ArgoCD syncs → controller decrypts → Secret ✓   │
└─────────────────────────────────────────────────────┘
```

| Concern                   | Solution                               |
| ------------------------- | -------------------------------------- |
| Secrets in Git            | Encrypted with `kubeseal` — safe       |
| Secret drift              | ArgoCD reconciles continuously         |
| Cluster rebuild           | Restore master key, ArgoCD resyncs     |
| Secret rotation           | Re-seal, commit, push — done           |
| Who can decrypt?          | Only the controller in your cluster    |

---

## Common Pitfalls

**"My pod is stuck in `CreateContainerConfigError`"**
The `Secret` doesn't exist yet. Check that the `SealedSecret` was applied and the controller decrypted it: `kubectl get secret demo-app-secret -n demo`

**"kubeseal says `cannot fetch certificate`"**
The controller isn't reachable. Check: `kubectl get pods -n kube-system -l app.kubernetes.io/name=sealed-secrets`

**"I sealed a secret for namespace `demo` but deployed it to `staging`"**
`SealedSecrets` are bound to a specific name and namespace at seal time. Re-seal with the correct namespace.

**"ArgoCD shows the app as Progressing forever"**
Check for a `LoadBalancer` service without an assigned IP. In a bare-metal homelab, use `NodePort` instead — ArgoCD can immediately assess it as healthy.

---

## Wrapping Up

You now have a fully GitOps-managed homelab cluster where **everything** — including secrets — lives in Git and is deployed automatically by ArgoCD. The workflow is:

- **Manifests** → commit → ArgoCD syncs
- **Secrets** → seal → commit → ArgoCD syncs → controller decrypts

No more `kubectl apply` sessions you'll forget about. No more secrets floating around in terminal history. Just Git, ArgoCD, and a cluster that always does what you told it to.

---

*If you found this series useful, share it with your fellow homelab enthusiasts. Got questions or ran into a different issue? Drop a comment — I read them all.*

*What are you planning to deploy with this setup? 👇*
