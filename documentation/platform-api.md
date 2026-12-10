# Platform API

## Overview

Platform API is a Quarkus application running in the Minikube Kubernetes cluster.

| Component | Configuration |
|---|---|
| Framework | Quarkus 3.15.7 |
| Java | 17 |
| Namespace | applications |
| Deployment | platform-api |
| Replicas | 1 |
| Container port | 8083 |
| Service type | NodePort |
| NodePort | 30083 |
| Database | PostgreSQL |

## Access

Minikube IP: `192.168.49.2`

| Endpoint | URL |
|---|---|
| Hello API | http://192.168.49.2:30083/api/hello |
| Health | http://192.168.49.2:30083/q/health |
| Liveness | http://192.168.49.2:30083/q/health/live |
| Readiness | http://192.168.49.2:30083/q/health/ready |
| Prometheus Metrics | http://192.168.49.2:30083/q/metrics |

## Deployment

Application source code:

`~/IdeaProjects/platform-api`

Helm chart:

`~/platform/applications/charts/app`

Release configuration:

`~/platform/applications/releases/platform-api/values.yaml`

Build application:

```bash
./mvnw clean package -DskipTests
```

Build image directly into Minikube:

```bash
minikube image build -t platform-api:1.0.0 -f src/main/docker/Dockerfile.jvm .
```

Deploy using Helm:

```bash
helm upgrade --install platform-api \
  applications/charts/app \
  -n applications \
  -f applications/releases/platform-api/values.yaml
```

## Kubernetes Operations

Check pods:

```bash
kubectl get pods -n applications
```

Check services:

```bash
kubectl get services -n applications
```

View application logs:

```bash
kubectl logs -n applications deployment/platform-api-app
```

Check deployment status:

```bash
kubectl rollout status deployment/platform-api-app -n applications
```

## Health Checks

Kubernetes uses the following endpoints:

- Liveness: `/q/health/live`
- Readiness: `/q/health/ready`

The liveness probe checks whether the application is alive.

The readiness probe checks whether the application is ready to receive traffic.
