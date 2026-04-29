# ACEest Fitness & Gym — DevOps CI/CD (Assignment 2)

This project contains a small Flask API plus DevOps deliverables:

- Flask app: `aceest_fitness_web/` (API entrypoint: `wsgi.py`)
- Unit tests: `tests/` (Pytest)
- Container build: `Dockerfile`
- CI/CD pipeline: `Jenkinsfile`
- Static analysis: `sonar-project.properties`
- Kubernetes manifests + deployment strategies: `k8s/`

The commands below are written for a **local Minikube** deployment and are meant to be copy/pasted exactly.

## What the app does (quick)

The API exposes:

- `GET /health` → returns `{ "status": "ok", "version": "<APP_VERSION>" }`
- `POST /clients`, `GET /clients`
- `POST /clients/<id>/workouts`, `GET /clients/<id>/workouts`

## Prerequisites

Install and have available on your PATH:

- Python 3
- Docker (daemon running)
- Minikube (install from the official docs: [minikube.sigs.k8s.io](https://minikube.sigs.k8s.io/docs/start/))
- kubectl
- curl

## Clean start (reset everything and redeploy)

Use this when you want to start from a completely clean slate (fresh cluster + fresh deploy).

What happens:
- Deletes the current Minikube cluster (if any).
- Recreates Minikube and verifies Kubernetes access.
- Builds the Docker image **inside Minikube’s Docker**.
- Deploys the rolling baseline and verifies `/health` using port-forward (most reliable on macOS).

```bash
# 0) Reset cluster
minikube delete

# 1) Start Minikube
minikube start
kubectl cluster-info
kubectl get nodes

# 2) Build image inside Minikube Docker
eval "$(minikube -p minikube docker-env)"
docker build -t aceest-fitness:1.0 .
docker images | grep aceest-fitness

# 3) Deploy (rolling)
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/rolling-deployment.yaml -f k8s/service.yaml
kubectl -n aceest set image deployment/aceest-web web=aceest-fitness:1.0
kubectl -n aceest rollout status deployment/aceest-web
kubectl -n aceest get pods,svc

# 4) Access service locally (recommended)
kubectl -n aceest port-forward svc/aceest-web 8080:80
```

In a second terminal:

```bash
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/clients
```

## Minikube (local) end-to-end commands

Run these from `DevopsAssignmen2-sound/`.

### 1) Start Minikube and verify kubectl

What happens:
- Starts a local Kubernetes cluster in a VM/container.
- Confirms `kubectl` can talk to the cluster.

```bash
minikube start
kubectl cluster-info
kubectl get nodes
```

### 2) Build the Docker image inside Minikube’s Docker

What happens:
- Points your terminal Docker client to the **Docker daemon inside Minikube**.
- Builds the image there, so Kubernetes can pull it **without Docker Hub**.

```bash
eval "$(minikube -p minikube docker-env)"
docker build -t aceest-fitness:1.0 .
docker images | grep aceest-fitness
```

### 3) Deploy the rolling update baseline

What happens:
- Creates the `aceest` namespace.
- Creates a Deployment with a RollingUpdate strategy and a Service.
- Sets the running image to `aceest-fitness:1.0`.
- Waits for the rollout to finish and prints pods/services.

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/rolling-deployment.yaml -f k8s/service.yaml
kubectl -n aceest set image deployment/aceest-web web=aceest-fitness:1.0
kubectl -n aceest rollout status deployment/aceest-web
kubectl -n aceest get pods,svc
```

If the rollout hangs and Pods show `ImagePullBackOff`, it usually means Kubernetes is trying to pull an image name that **does not exist inside Minikube**.
The most common fix is to re-run step (2) (the `docker-env` + `docker build`) and then set the image again:

```bash
eval "$(minikube -p minikube docker-env)"
docker build -t aceest-fitness:1.0 .
kubectl -n aceest set image deployment/aceest-web web=aceest-fitness:1.0
kubectl -n aceest rollout status deployment/aceest-web
```

### 4) Get the endpoint URL and test `/health`

What happens:
- Minikube exposes the Service URL on your machine.
- `curl` calls `/health` to confirm the app is reachable and running.

```bash
minikube service -n aceest aceest-web --url
# copy the printed URL, then:
curl "$(minikube service -n aceest aceest-web --url)/health"
```

## Blue/Green commands (with rollback)

Blue/Green uses two Deployments (`blue` and `green`) and a Service selector you can flip to switch traffic instantly.

### 5) Apply blue/green manifests

What happens:
- Creates `aceest-web-blue`, `aceest-web-green`, and the switching Service `aceest-web-bg`.

```bash
kubectl apply -f k8s/bluegreen.yaml
kubectl -n aceest set image deployment/aceest-web-blue web=aceest-fitness:1.0
kubectl -n aceest set image deployment/aceest-web-green web=aceest-fitness:1.0
kubectl -n aceest get deploy,svc
```

### 6) Start with BLUE serving traffic

What happens:
- Ensures only blue has replicas.
- Points the `aceest-web-bg` Service selector to `track=blue`.
- Calls `/health` via the Service URL.

```bash
kubectl -n aceest scale deploy/aceest-web-blue --replicas=2
kubectl -n aceest scale deploy/aceest-web-green --replicas=0
kubectl -n aceest patch svc aceest-web-bg -p '{"spec":{"selector":{"app":"aceest-web","track":"blue"}}}'
minikube service -n aceest aceest-web-bg --url
curl "$(minikube service -n aceest aceest-web-bg --url)/health"
```

### 7) Switch traffic to GREEN (blue→green)

What happens:
- Brings up green replicas.
- Switches Service selector to `track=green` (instant cutover).

```bash
kubectl -n aceest scale deploy/aceest-web-green --replicas=2
kubectl -n aceest patch svc aceest-web-bg -p '{"spec":{"selector":{"app":"aceest-web","track":"green"}}}'
curl "$(minikube service -n aceest aceest-web-bg --url)/health"
```

### 8) Rollback to BLUE

What happens:
- Switches Service selector back to `track=blue` (instant rollback).

```bash
kubectl -n aceest patch svc aceest-web-bg -p '{"spec":{"selector":{"app":"aceest-web","track":"blue"}}}'
curl "$(minikube service -n aceest aceest-web-bg --url)/health"
```

## Canary commands (replica-weighted traffic)

Canary here is done by running **stable + canary** Deployments behind the same Service. The approximate traffic split is controlled by the **replica ratio**.

### 9) Apply canary manifests

What happens:
- Creates stable and canary Deployments and a Service that routes to both.
- Sets both images to `aceest-fitness:1.0`.
- Waits for both rollouts to be ready.

```bash
kubectl apply -f k8s/canary.yaml
kubectl -n aceest set image deployment/aceest-web-stable web=aceest-fitness:1.0
kubectl -n aceest set image deployment/aceest-web-canary web=aceest-fitness:1.0
kubectl -n aceest rollout status deployment/aceest-web-stable
kubectl -n aceest rollout status deployment/aceest-web-canary
minikube service -n aceest aceest-web-canary --url
```

### 10) Increase canary “weight” (more canary replicas)

What happens:
- Increases canary replicas, shifting more requests to canary over time.

```bash
kubectl -n aceest scale deploy/aceest-web-canary --replicas=2
kubectl -n aceest get deploy
```

### 11) Rollback canary (all traffic effectively stable)

What happens:
- Scales canary back to 0 replicas (removing canary from traffic).

```bash
kubectl -n aceest scale deploy/aceest-web-canary --replicas=0
kubectl -n aceest get deploy
```

## If `minikube service ... --url` doesn’t work on your setup

Use port-forward (Service stays ClusterIP, you forward it to localhost):

```bash
kubectl -n aceest port-forward svc/aceest-web 8080:80
# then:
curl http://127.0.0.1:8080/health
```

