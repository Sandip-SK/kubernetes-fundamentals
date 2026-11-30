# Kubernetes Fundamentals

This project demonstrates a simple Flask application deployed on Kubernetes with common production-style resources such as health probes, autoscaling, ingress, secrets, config maps, persistent storage, network policy, and Prometheus monitoring.

## Project structure

- `app/app.py` – Flask API with application, health, test, and metrics endpoints
- `app/Dockerfile` – container image definition
- `app/requirements.txt` – Python dependencies
- `k8s/` – Kubernetes manifests for deployment, networking, scaling, configuration, and storage
- `monitoring-values.yaml` – optional kube-prometheus-stack values

## Application behavior

The Python app exposes:

- `/` → returns a JSON message and the pod hostname
- `/health` → returns `{"status": "healthy"}`
- `/error` → returns HTTP 500 for alert and error-handling tests
- `/slow` → waits two seconds before returning, useful for latency tests
- `/metrics` → exposes Prometheus metrics

This makes it suitable for Kubernetes startup, readiness, and liveness probes.

## Prerequisites

- Docker
- `kubectl` configured to a cluster
- Python 3.9+
- Optional: NGINX Ingress Controller for the Ingress manifest

## Run locally

1. Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

2. Install dependencies and run the app:

```bash
pip install -r app/requirements.txt
python app/app.py
```

3. Test locally:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
```

## Build and run with Docker

```bash
docker build -t kubernetes-fundamentals:5.0 -f app/Dockerfile app/
docker run -p 5000:5000 kubernetes-fundamentals:5.0
```

## Run with Docker Compose

Start the API with:

```bash
docker compose up --build
```

The API is available at `http://localhost:5000/`. Check its health at `/health`.
Stop the service with `Ctrl+C`, or run `docker compose down` in another terminal.

## Kubernetes deployment

Apply the manifests in the order below:

```bash
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secret.yml
kubectl apply -f k8s/postgres-pvc.yml
kubectl apply -f k8s/deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ingress.yml
kubectl apply -f k8s/hpa.yml
kubectl apply -f k8s/pdb.yml
kubectl apply -f k8s/allow-only-testclient-np.yml
```

The Deployment expects the local image `kubernetes-fundamentals:5.0`. For a remote cluster, tag and push the image to a registry, then update the `image` field in `k8s/deployment.yml`.

Optional storage demonstration pod:

```bash
kubectl apply -f k8s/storage-test.yml
```

To test a workload with resource pressure:

```bash
kubectl apply -f k8s/pending-pod.yml
```

## Check workload status

```bash
kubectl get pods
kubectl get deploy
kubectl get svc
kubectl get ingress
kubectl get hpa
kubectl describe pod <pod-name>
```

## Accessing the app

The Ingress manifest routes requests for `api.local` to the service.

If you are using a local cluster with ingress support, add an entry such as:

```text
127.0.0.1 api.local
```

Then open:

```text
http://api.local/
```

You can also port-forward directly to the service for testing:

```bash
kubectl port-forward service/kubernetes-fundamentals 8080:80
curl http://localhost:8080/
```

To use port 5000 locally instead:

```bash
kubectl port-forward service/kubernetes-fundamentals 5000:80
curl http://localhost:5000/
```

## Monitoring

The application publishes request counters and latency histograms at `/metrics`. `k8s/servicemonitor.yml` configures a Prometheus instance from the `monitoring` namespace to scrape the service every 15 seconds. `k8s/latency-alert.yml` creates a `HighRequestLatency` alert when p95 latency exceeds 500 ms for two minutes.

Install the Prometheus Operator stack first if it is not already present:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
	--namespace monitoring --create-namespace \
	-f monitoring-values.yaml
```

Then apply the monitoring resources:

```bash
kubectl apply -f k8s/servicemonitor.yml
kubectl apply -f k8s/latency-alert.yml
```

Generate latency for testing:

```bash
curl http://localhost:5000/slow
```

## Included Kubernetes features

This repository includes examples for:

- RollingUpdate deployments
- Liveness and readiness probes
- Resource requests and limits
- ConfigMaps and Secrets
- ClusterIP Service
- Ingress routing
- HorizontalPodAutoscaler
- PodDisruptionBudget
- NetworkPolicy
- PersistentVolumeClaim attached to a test pod
- Prometheus ServiceMonitor and latency alert

## Cleanup

```bash
kubectl delete -f k8s/ingress.yml
kubectl delete -f k8s/service.yml
kubectl delete -f k8s/deployment.yml
kubectl delete -f k8s/hpa.yml
kubectl delete -f k8s/pdb.yml
kubectl delete -f k8s/allow-only-testclient-np.yml
kubectl delete -f k8s/configmap.yml
kubectl delete -f k8s/secret.yml
kubectl delete -f k8s/postgres-pvc.yml
kubectl delete -f k8s/storage-test.yml
kubectl delete -f k8s/pending-pod.yml
kubectl delete -f k8s/latency-alert.yml
kubectl delete -f k8s/servicemonitor.yml
```

## Notes

- Update `k8s/deployment.yml` to point to your own image if you push it to a registry.
- Secret values in `k8s/secret.yml` should be populated before real use.
- The ServiceMonitor and PrometheusRule require the Prometheus Operator CRDs from kube-prometheus-stack.
- The project is intended as a learning-focused example for Kubernetes fundamentals and common deployment patterns.
