# Kubernetes Assignment: Fix the Broken Deployment Strategies

This project is a live dashboard for Kubernetes deployment strategies. Every colored box on the page is **one real backend pod**. When the project works, you can watch Recreate, Rolling Update, Blue/Green and Canary happen live, and a traffic bar shows which version is really answering users.

**Right now it does not work.** We broke this repository on purpose in **19 places**. Your job as a DevOps engineer is to find every problem, fix it, get the whole system running live, and prove it with screenshots.

---

## The assignment

### What is broken
- There are **exactly 19 problems**.
- They can be anywhere in the repository: application code, Dockerfiles, Kubernetes manifests, cluster config or build tooling.
- Every problem is a real mistake you will meet at work: a wrong value, a wrong name, a missing permission, a wrong path, a wrong order, a mismatch between two files.
- The Go code compiles and the frontend type-checks. Nothing is caught at compile time. You have to build, deploy, observe and debug.
- One problem can hide another. Fixing one often shows you the next.

### Tools you should use
`docker build` / `docker run`, `kubectl get / describe / logs / events`, `kubectl get endpoints`, `kubectl auth can-i`, `kubectl port-forward`, `curl`, the browser DevTools (Console and Network tabs), and [docs/architecture.md](docs/architecture.md), which describes how the system is **supposed** to work.

### Rules
1. Fork this repository (or use the template), create a branch named `fix/<your-name>`, and fix the problems there.
2. Fix the root cause. Do not delete features, skip steps or hard-code around a problem.
3. Do not rename the Deployments, Services, namespace, images or make targets. The e2e test and the Makefile depend on them.
4. One fix = one commit is recommended (for example `fix #7: ...`). It makes your work easy to review.

### What you must submit
1. **Your repository link** (the branch with all fixes).
2. **The solution table** below, filled in, in your `README.md`.
3. **Screenshots** (put them in a `screenshots/` folder and link them in your README):

| # | Screenshot | What it must show |
|---|---|---|
| S1 | [`make up`](screenshots/S1-make-up.png) ([raw output](screenshots/S1-make-up.log)) | finishes with `Dashboard ready → http://localhost:30080` |
| S2 | [`kubectl get pods,svc`](screenshots/S2-pods-services.png) ([raw output](screenshots/S2-pods-services.log)) | the dashboard pod `Running` and `1/1` ready |
| S3 | Dashboard, Recreate ([gap](screenshots/S3-recreate-gap.png), [v2 only](screenshots/S3-recreate-v2.png)) | during `make upgrade TO=v2`: a gap with "unreachable" traffic, then v2 only |
| S4 | Dashboard, Rolling Update ([overlap](screenshots/S4-rolling-overlap.png)) | during `make upgrade TO=v2`: royalblue **and** mediumseagreen boxes serving at the same time, no errors |
| S5 | Dashboard, Rolling Update with v4 ([stuck v4](screenshots/S5-v4-stuck.png)) | `make upgrade TO=v4`: the purple pod never becomes ready and v1 keeps serving (then `make undo`) |
| S6 | Dashboard, Blue/Green ([green idle](screenshots/S6-blue-green-idle.png), [switched](screenshots/S6-blue-green-switched.png)) | after `make bg-deploy-green`: green pods ready but "no traffic"; then after `make bg-switch`: 100% green |
| S7 | Dashboard, Canary ([~10%](screenshots/S7-canary-10.png), [~30%](screenshots/S7-canary-30.png)) | `make canary-deploy TO=v2`: about 10% of traffic on v2; then `make canary-30`: about 30% |
| S8 | Dashboard, bad canary ([errors](screenshots/S8-bad-canary.png)) | `make canary-deploy TO=v3`: red ring on the orange pod, errors in the traffic bar; then `make canary-abort` |
| S9 | [`make e2e`](screenshots/S9-e2e.png) ([raw output](screenshots/S9-e2e.log)) | the terminal ends with `ALL STRATEGIES PASSED` |

The connection badge at the top of the dashboard must say **live** in every dashboard screenshot.
For terminal evidence, the PNGs capture the command output; the corresponding raw logs are linked above.

### Solution table
Problems are numbered in the order **I** found them.

| Problem # | File | Line(s) | What was wrong | How I fixed it | How I found it (command / symptom) |
|---|---|---|---|---|---|
| 1 | `Makefile` | 9 | The make targets defaulted to `color-demos`, but the manifests and dashboard use `color-demo`. | Set `NS` to `color-demo` so applies, waits, and queries use the same namespace. | `make up` failed with a manifest/namespace mismatch. |
| 2 | `backend/Dockerfile` | 31 | The binary was copied to `/app/color-backend` but the entrypoint tried to execute `/color-backend`. | Point the entrypoint at `/app/color-backend`. | `docker run --rm color-backend:v1` failed: `stat /color-backend: no such file or directory`. |
| 3 | `kind/cluster.yaml` | 12 | kind forwarded NodePort `30008`, while the dashboard Service uses `30080`. | Map container port `30080` to host port `30080`. | Compared the kind mapping with `nodePort: 30080`; the ports must match for localhost access. |
| 4 | `k8s/base/10-dashboard-rbac.yaml` | 33 | The RoleBinding referenced `pods-reader`, but the Role is named `pod-reader`. | Point `roleRef.name` to the existing `pod-reader` Role. | RBAC inspection showed the reference name did not match the Role resource. |
| 5 | `k8s/base/10-dashboard-rbac.yaml` | 19 | The dashboard could list pods but could not watch them, as required by the informer. | Add the read-only `watch` verb. | The architecture requires a pod watch; verified the service account with `kubectl auth can-i watch pods -n color-demo`. |
| 6 | `dashboard/Dockerfile` | 26 | The image copied only Vite's `assets/` directory, omitting `index.html`. | Copy the complete `/web/build` directory to `/static`. | The Vite build produced `/web/build/index.html`, but the Docker copy omitted it. |
| 7 | `dashboard/Dockerfile` | 27 | `STATIC_DIR` pointed to `/web`, not the directory containing the copied frontend. | Set `STATIC_DIR=/static`. | Compared the runtime directory with the Dockerfile copy destination. |
| 8 | `backend/Dockerfile` | 23 | The image exported `COLOUR`, while the backend reads `COLOR`, so configured versions fell back to the default color. | Export the `COLOR` environment variable from the build argument. | Compared Docker build-arg wiring with `backend/config.go` and the API's `color` response. |
| 9 | `backend/config.go` | 24 | The backend defaulted to port `8000`, while the image and Kubernetes probes/services use `8080`. | Make `8080` the default port. | Compared the backend fallback with `EXPOSE` and `containerPort` values. |
| 10 | `backend/app.go` | 49 | The error branch was taken for random values above the configured rate, making a 30% failure rate produce roughly 70% errors. | Return an error when the random value is below `ErrorRate`. | Compared the probability condition with the intended v3 30% failure behavior; verified the bad-canary error count. |
| 11 | `k8s/base/20-dashboard.yaml` | 29 | The dashboard container port was `8080`, but the Go server listens on `8081`. | Set the declared HTTP container port to `8081`. | Compared the deployment port with the server's `LISTEN=:8081` setting. |
| 12 | `k8s/base/20-dashboard.yaml` | 38 | The traffic probe targeted Service port `8080`; `color-backend` exposes Service port `80`. | Use the Service's default port in `TARGET_URL`. | `kubectl get svc` showed `color-backend` serves `80/TCP`, not `8080`. |
| 13 | `frontend/src/socket.ts` | 4–6 | The WebSocket URL dropped the page's port, so a NodePort page tried connecting to `/ws` on the default port. | Preserve `Location.port` when building the WebSocket URL. | Browser Network/Console showed the WebSocket endpoint did not use the dashboard NodePort. |
| 14 | `frontend/src/group.ts` | 17, 21 | Pod groups were keyed by pod name instead of version, splitting each version into separate groups. | Use `p.version` for both map lookup and insertion. | Compared the snapshot's six v1 pods with the intended single v1 group in the dashboard. |
| 15 | `dashboard/main.go` | 52–55 | The lazy pod lister was created after `factory.Start`, so the pod informer was never registered or synced. | Create the lister before starting and syncing the shared informer factory. | `/api/state` had an empty `pods` array while `kubectl get pods` and the traffic probe showed live backends. |
| 16 | `k8s/strategies/rolling/deployment.yaml` | 46 | The Rolling Update readiness probe called `/ready`, but the backend serves `/readyz`. | Point the probe at `/readyz`. | Compared the probe path with the backend route; the bad path prevents new replicas becoming Ready. |
| 17 | `k8s/strategies/blue-green/service.yaml` | 18 | The initial live Service selected green before the blue deployment was live. | Default the selector to `slot: blue`; `make bg-switch` changes it to green. | Blue/Green requires v1 to serve before the switch; checked the Service selector against blue pod labels. |
| 18 | `k8s/strategies/canary/service.yaml` | 14–15 | The Service selected only `track: stable`, excluding all canary replicas. | Remove the track selector so both stable and canary pods are endpoints. | The canary ratio requires both tracks behind one Service; verified with `kubectl get endpoints`. |
| 19 | `Makefile` | 135 | `canary-deploy` tried to update a container named `app`, but the canary container is named `canary`. | Use `canary=` in the `kubectl set image` command. | Compared the make command with the container name in `deployment-canary.yaml`; `make canary-deploy TO=v2` then completed. |

### Grading
| What | Marks |
|---|---|
| Each correctly found **and** correctly fixed problem, explained in the table | 4 × 19 = 76 |
| Screenshots S1 to S9, all showing a working live system | 24 |
| **Total** | **100** |

All 19 problems fixed and every screenshot showing a working system = **100%**. A problem listed without a correct fix, or a fix without an explanation, does not count.

---

## User guide (how the project works when it is fixed)

## Prerequisites
| Tool | Version | Check |
|---|---|---|
| Docker | running daemon | `docker ps` |
| Go | 1.26 | `go version` |
| Node.js | 24 | `node --version` |
| kubectl | any recent | `kubectl version --client` |
| make | any | `make --version` |
| jq | any (used by `make e2e`) | `jq --version` |
| kind | v0.33.0 | `kind version` |

If `kind` is missing, install it with Go:

```bash
make kind-install      # runs: go install sigs.k8s.io/kind@v0.33.0
```

Make sure `$(go env GOPATH)/bin` is in your `PATH`.

## Quick start
```bash
make up                # kind cluster + all images + dashboard (first run: a few minutes)
make open              # prints http://localhost:30080 (and tries to open a browser)
make rolling-start     # deploy v1 x6 with a rolling-update Deployment
make upgrade TO=v2     # roll out v2 and watch the boxes change
```

Open http://localhost:30080 before you run the last two commands. When everything works you will see six royalblue boxes turn into six mediumseagreen boxes, one by one, with no errors.

## The four images
All four images are built from one Dockerfile with different build arguments.

| Image | Color | Behaviour | Lesson |
|---|---|---|---|
| `color-backend:v1` | royalblue | healthy | baseline |
| `color-backend:v2` | mediumseagreen | healthy | normal upgrade |
| `color-backend:v3` | darkorange | 30% HTTP 500, but passes readiness | readiness is not correctness; a bad canary |
| `color-backend:v4` | mediumpurple | never ready | stuck rollout; `maxUnavailable: 0` protects users |

## Command cheat-sheet
Run `make help` to list every target. In the tables, `$KUBECTL` means:

```bash
export KUBECTL="kubectl --context kind-deploy-demo -n color-demo"
```

### Cluster, images and dashboard
| make target | What it does | Raw command |
|---|---|---|
| `make up` | cluster + images + dashboard | `make cluster-up load dashboard` |
| `make cluster-up` | create the kind cluster (skipped if it exists) | `kind create cluster --config kind/cluster.yaml` |
| `make cluster-down` | delete the cluster | `kind delete cluster --name deploy-demo` |
| `make images` | build all images | `docker build -t color-backend:v1 ...` (see `make image-backend`, `make image-dashboard`) |
| `make load` | copy images into the kind nodes | `kind load docker-image --name deploy-demo color-backend:v1 color-backend:v2 color-backend:v3 color-backend:v4 color-dashboard:dev` |
| `make dashboard` | deploy or redeploy the dashboard | `$KUBECTL apply -f k8s/base/`<br>`$KUBECTL rollout restart deploy/color-dashboard`<br>`$KUBECTL rollout status deploy/color-dashboard --timeout=120s` |
| `make status` | show deployments, replicasets, pods, services | `$KUBECTL get deploy,rs,pods,svc -o wide` |
| `make reset` | remove the demo app, keep the dashboard | `$KUBECTL delete deploy,svc -l app=color-backend --ignore-not-found` |

### Recreate
| make target | Raw command |
|---|---|
| `make recreate-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/recreate/` and `$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make upgrade TO=v2` | `$KUBECTL set image deploy/color-backend app=color-backend:v2`<br>`$KUBECTL annotate deploy/color-backend kubernetes.io/change-cause="upgrade to v2" --overwrite`<br>`$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make history` | `$KUBECTL rollout history deploy/color-backend` |
| `make undo` | `$KUBECTL rollout undo deploy/color-backend`<br>`$KUBECTL rollout status deploy/color-backend --timeout=180s` |

### Rolling Update
`upgrade`, `history` and `undo` are the same targets as for Recreate.

| make target | Raw command |
|---|---|
| `make rolling-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/rolling/` and `$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make upgrade TO=v2` (or `v3`, `v4`) | `$KUBECTL set image deploy/color-backend app=color-backend:v2` + `annotate` + `rollout status` (see above) |
| `make history` | `$KUBECTL rollout history deploy/color-backend` |
| `make undo` | `$KUBECTL rollout undo deploy/color-backend` + `rollout status` |

### Blue/Green
| make target | Raw command |
|---|---|
| `make bg-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/blue-green/deployment-blue.yaml -f k8s/strategies/blue-green/service.yaml` and `$KUBECTL rollout status deploy/color-backend-blue --timeout=180s` |
| `make bg-deploy-green` | `$KUBECTL apply -f k8s/strategies/blue-green/deployment-green.yaml -f k8s/strategies/blue-green/service-preview.yaml` and `$KUBECTL rollout status deploy/color-backend-green --timeout=180s` |
| `make bg-switch` | `$KUBECTL patch service color-backend -p '{"spec":{"selector":{"app":"color-backend","slot":"green"}}}'` |
| `make bg-rollback` | `$KUBECTL patch service color-backend -p '{"spec":{"selector":{"app":"color-backend","slot":"blue"}}}'` |
| `make bg-retire-blue` | `$KUBECTL scale deploy/color-backend-blue --replicas=0` |

### Canary
| make target | Raw command |
|---|---|
| `make canary-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/canary/deployment-stable.yaml -f k8s/strategies/canary/service.yaml` and `$KUBECTL rollout status deploy/color-backend-stable --timeout=180s` |
| `make canary-deploy TO=v2` (or `TO=v3`) | `$KUBECTL apply -f k8s/strategies/canary/deployment-canary.yaml`<br>`$KUBECTL set image deploy/color-backend-canary app=color-backend:v2`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=1`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s` |
| `make canary-30` | `$KUBECTL scale deploy/color-backend-canary --replicas=3`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=7` |
| `make canary-50` | `$KUBECTL scale deploy/color-backend-canary --replicas=5`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=5` |
| `make canary-promote TO=v2` | `$KUBECTL set image deploy/color-backend-stable app=color-backend:v2`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL rollout status deploy/color-backend-stable --timeout=300s`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=0` |
| `make canary-abort` | `$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL rollout status deploy/color-backend-stable --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=0` |

Abort order matters: restore stable capacity **first**, then remove the canary.

## Reading the dashboard
**Pod boxes.** Each box is one backend pod. The color is the version.

| What you see | Meaning |
|---|---|
| Dashed outline | **Pending**: the pod exists but is not running yet |
| Animated stripes | **Starting**: running but not ready (receives no traffic) |
| Solid color | **Ready** and serving traffic |
| Dimmed, with a "no traffic" badge | Ready, but receives no traffic (for example the idle green slot) |
| Faded and a bit smaller | **Terminating** |
| Red ring | The pod is returning errors (HTTP 500) |

**Panel header.** `v2 · 3/4 ready · 40% of traffic` means 3 of 4 pods of version v2 are Ready, and v2 answered 40% of recent requests.

**Traffic bar.** It shows who answered the **last 100 requests**. The dashboard sends 20 requests per second through the Service named `color-backend`, so the bar covers about 5 seconds and always lags a little. A segment called **unreachable** means no pod answered.

**Event log.** A list of changes, built in the browser by comparing snapshots: `+ pod created`, `Starting → Ready`, `- pod removed`, `traffic: v2 now serves 60%`.

Details: [docs/architecture.md](docs/architecture.md).

## Project layout
```
.
├── README.md
├── Makefile                           # every command used in this assignment
├── kind/cluster.yaml                  # kind cluster: 1 control plane + 2 workers
├── backend/                           # color API (Go, standard library only)
│   ├── config.go  app.go  main.go
│   └── Dockerfile
├── dashboard/                         # in-cluster watcher + WebSocket server (Go)
│   ├── main.go  config.go
│   ├── internal/traffic/   window.go prober.go
│   ├── internal/pods/      status.go identity.go
│   ├── internal/state/     snapshot.go
│   ├── internal/hub/       hub.go
│   ├── internal/server/    server.go
│   └── Dockerfile                     # builds frontend + dashboard into one image
├── frontend/                          # Vite + TypeScript page
│   └── src/ types.ts format.ts group.ts events.ts render.ts socket.ts main.ts style.css
├── k8s/
│   ├── base/ 00-namespace.yaml 10-dashboard-rbac.yaml 20-dashboard.yaml
│   └── strategies/
│       ├── recreate/   deployment.yaml service.yaml
│       ├── rolling/    deployment.yaml service.yaml
│       ├── blue-green/ deployment-blue.yaml deployment-green.yaml service.yaml service-preview.yaml
│       └── canary/     deployment-stable.yaml deployment-canary.yaml service.yaml
├── scripts/e2e.sh                     # end-to-end test of every strategy
└── docs/architecture.md               # how the system is supposed to work
```

## End-to-end test
```bash
make e2e      # drives every strategy on the live cluster and checks /api/state
```

`make e2e` needs `make up` first, plus `curl` and `jq`. When everything is fixed it ends with `ALL STRATEGIES PASSED`.

## Clean up
```bash
make reset          # remove the demo app, keep the dashboard (between strategies)
make cluster-down   # delete the whole kind cluster
```
