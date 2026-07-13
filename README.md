# ArgoCD Demo App

A minimal but complete two-tier app for testing an ArgoCD setup end to end.

```
frontend (nginx)  ──/api/ proxy──▶  backend (http-echo)
        ▲
     Ingress (demo.127.0.0.1.sslip.io)   +   ClusterIP Services
        ▲
   Argo CD  ──watches this repo, applies & keeps it in sync──▶  cluster
```

## What's in here

```
argocd-demo/
├── application.yaml            ← the Argo CD Application (a POINTER to the app/ folder). Apply this once.
├── app/                        ← the actual Kubernetes manifests Argo CD deploys
│   ├── kustomization.yaml      ← lists the resources below (Argo CD runs `kustomize build`)
│   ├── namespace.yaml
│   ├── backend-deployment.yaml   backend-service.yaml       (http-echo, ClusterIP :5678)
│   ├── frontend-configmap.yaml   (nginx config + index.html)
│   ├── frontend-deployment.yaml  frontend-service.yaml      (nginx, ClusterIP :80 → :8080)
│   └── ingress.yaml
└── README.md
```

**Key idea:** `application.yaml` doesn't *contain* the app — it points at the `app/` folder. Argo CD renders that folder and applies the Deployments, Services, ConfigMap, and Ingress inside it. One Application, many manifests.

Only public images are used (`hashicorp/http-echo`, `nginxinc/nginx-unprivileged`), so nothing needs building.

---

## Step 1 — Push this to GitHub

```bash
cd argocd-demo
git init && git add . && git commit -m "feat: argocd demo app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```
The repo can be **public** (simplest). For a private repo you'd register credentials in Argo CD first (`argocd repo add`).

## Step 2 — Install Argo CD (if you haven't)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server   # wait until it's up
```

Open the UI (optional but recommended — you'll *watch* the sync happen):
```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443   # then browse https://localhost:8080
# username: admin   password:
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

## Step 3 — Point the Application at your repo and apply it

Edit `application.yaml`: set `repoURL` to your repo (and `targetRevision` to `master` if that's your branch). Then:
```bash
kubectl apply -f application.yaml
```
Watch it converge:
```bash
kubectl -n argocd get applications        # SYNC STATUS should go Synced, HEALTH Healthy
kubectl -n demo-app get pods              # backend + 2 frontend pods should be Running
```
(Or just watch the tree turn green in the UI.)

## Step 4 — See the app

**Option A — port-forward (works on any cluster, no ingress needed):**
```bash
kubectl -n demo-app port-forward svc/frontend 8080:80
# open http://localhost:8080  → click "Call backend /api/" → you should see the http-echo response
```

**Option B — Ingress (the realistic path):**

`ingressClassName: nginx` in `app/ingress.yaml` is already correct for ingress-nginx (minikube, kind, Docker Desktop). For **default k3d** change it to `traefik`.

**kind (what you're using):** kind ships no ingress controller and needs host port mappings, so:
```bash
# 1. Create the cluster WITH port mappings (kind can't add them after creation):
kind create cluster --name argocd-demo --config kind-config.yaml

# 2. Install the ingress-nginx build made for kind:
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl -n ingress-nginx wait --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=120s

# 3. (then install Argo CD and apply the Application as in Steps 2–3)
```
Now open **http://demo.127.0.0.1.sslip.io/** (sslip.io resolves that name to 127.0.0.1, which your port mappings forward into the cluster).

> If your existing kind cluster was created **without** `kind-config.yaml`, its ports aren't mapped and the Ingress won't be reachable on localhost. Either recreate it with the config above, or just use **Option A (port-forward)** — the app works identically.

Other runtimes: **minikube** → `minikube tunnel` in a separate terminal; **Docker Desktop** → ingress-nginx is reachable on localhost:80 once installed.

---

## Step 5 — The demo that proves GitOps: drift & self-heal

With `selfHeal: true`, manual changes are reverted. Try it:
```bash
kubectl -n demo-app scale deployment frontend --replicas=5
kubectl -n demo-app get pods -w        # you'll see it briefly go to 5…
# …then Argo CD notices live ≠ Git (Git says 2) and reverts it back to 2, within seconds.
```
In the UI the app flashes **OutOfSync** and returns to **Synced** on its own. That is the whole point of ArgoCD in one command: **the cluster is not the source of truth — Git is.**

To *actually* run 5 replicas, change `replicas: 2 → 5` in `app/frontend-deployment.yaml`, commit, and push. Argo CD picks up the commit and rolls it out. (No webhook configured yet? It polls every ~3 min — click **Refresh** in the UI to see it immediately.)

## Cleanup

```bash
kubectl delete -f application.yaml     # removes the app (prune deletes the workloads too)
# or keep the app and just: kubectl delete namespace demo-app
```

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| App stuck **OutOfSync**, never syncs | Auto-sync works, but check `repoURL`/`path`/`targetRevision` are correct; `kubectl -n argocd logs deploy/argocd-application-controller` |
| App **Missing** / `ComparisonError` | Wrong repo URL or branch, or the repo is private (register it with `argocd repo add`) |
| Merged a change but nothing happened | ~3-min poll — click **Refresh** in the UI, or add a webhook |
| Ingress host doesn't load | `ingressClassName` doesn't match your controller, or the controller isn't reachable on localhost — use the port-forward option instead |
| Frontend pod CrashLoop | Usually a typo in the ConfigMap nginx config — `kubectl -n demo-app logs deploy/frontend` |
