# ArgoCD Homelab GitOps

Companion repository for the two-part blog series on GitOps and Sealed Secrets for your homelab Kubernetes cluster.

![ArgoCD dashboard showing deployed applications](docs/images/argocd-dashboard.png)

## Blog Series

| Part | Title | Topics |
| ---- | ----- | ------ |
| [Part 1](docs/part1-argocd.md) | GitOps on Your Homelab — Getting Started with ArgoCD | Install ArgoCD, deploy an app, the GitOps feedback loop |
| [Part 2](docs/part2-sealed-secrets.md) | Never Commit Secrets to Git Again — Sealed Secrets + ArgoCD | Install Sealed Secrets, seal credentials, GitOps-managed secrets |

## Repository Structure

```text
argocd-homelab-gitops/
├── docs/
│   ├── part1-argocd.md              # Part 1 blog post
│   └── part2-sealed-secrets.md      # Part 2 blog post
├── demo-app/
│   ├── namespace.yaml               # demo namespace
│   ├── deployment.yaml              # nginx app (updated in Part 2 to use a secret)
│   └── service.yaml                 # NodePort service on port 30080
├── argocd-application.yaml          # ArgoCD Application pointing at demo-app/
├── .gitignore                       # Blocks plain secret files from Git
└── README.md
```

## Quick Start

### Part 1 — Deploy the demo app via ArgoCD

Follow [docs/part1-argocd.md](docs/part1-argocd.md) to install ArgoCD and deploy the demo app.

Then apply the ArgoCD Application from this repo (update `repoURL` to your fork first):

```bash
kubectl apply -f argocd-application.yaml
```

### Part 2 — Add Sealed Secrets

Follow [docs/part2-sealed-secrets.md](docs/part2-sealed-secrets.md) to install Sealed Secrets, seal the demo app secret, and let ArgoCD deploy it.

```bash
# Generate and seal the demo secret (run this locally — never commit demo-app-secret.yaml)
kubectl create secret generic demo-app-secret \
  --namespace demo \
  --from-literal=api-key="your-api-key-here" \
  --dry-run=client -o yaml \
  | kubeseal \
      --controller-name=sealed-secrets-controller \
      --controller-namespace=kube-system \
      --format=yaml > demo-app/demo-app-secret-sealed.yaml

git add demo-app/demo-app-secret-sealed.yaml
git commit -m "feat: add sealed secret"
git push
```

## Prerequisites

- Kubernetes cluster (k3s, minikube, kind)
- `kubectl` and `helm` v3
- `kubeseal` (Part 2 only)
