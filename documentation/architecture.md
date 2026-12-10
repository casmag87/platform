# Platform Architecture

## 1. Overview

The platform provides a reusable Kubernetes environment for deploying and managing applications.

The environment is based on Minikube, Kubernetes, Helm and a separate Docker-based observability stack.

The architecture separates application workloads from observability infrastructure.

## 2. Architecture Goals

- Provide a reusable Kubernetes platform.
- Deploy applications using Helm.
- Separate applications into Kubernetes namespaces.
- Provide persistent storage for stateful workloads.
- Monitor applications using Prometheus and Grafana.
- Collect logs using Loki.
- Collect traces using Tempo.
- Support application metrics through OpenTelemetry and Prometheus.
- Keep observability infrastructure outside Kubernetes.

## 3. High-Level Architecture

```text
                    Development Machine
                           |
             +-------------+-------------+
             |                           |
             v                           v
       Kubernetes / Minikube        Docker Environment
       ---------------------        ------------------
       |                   |        |                |
       | applications      |        | Prometheus     |
       |                   |        | Grafana        |
       |  - PostgreSQL     |        | Alertmanager   |
       |  - Applications   |        | Loki           |
       |                   |        | Tempo          |
       | infrastructure   |        | OTel Collector |
       |                   |        |                |
       +-------------------+        +----------------+
             |                           ^
             |                           |
             +------ Metrics, Logs, -----+
                     and Traces
```

## 4. Infrastructure

### Kubernetes

| Component | Configuration |
|---|---|
| Distribution | Minikube |
| Driver | Docker |
| Kubernetes version | 1.37.0 |
| Node IP | 192.168.49.2 |
| Container runtime | containerd |

### Namespaces

The platform uses separate namespaces to organize workloads.

| Namespace | Purpose |
|---|---|
| applications | Application workloads and databases |
| infrastructure | Platform infrastructure components |

### Helm

Helm is used to package, configure and deploy Kubernetes applications.

Chart location:

```text
~/platform/applications/charts/
```

Current charts:

```text
charts/
├── app/
└── postgresql/
```

Application-specific release values:

```text
~/platform/applications/releases/
```

## 5. Observability Architecture

Observability services run independently in Docker.

| Component | Purpose | Port |
|---|---|---|
| Prometheus | Metrics collection | 9090 |
| Grafana | Dashboards and visualization | 3000 |
| Alertmanager | Alert management | 9093 |
| Loki | Log aggregation | 3100 |
| Tempo | Distributed tracing | 3200 |
| OpenTelemetry Collector | Telemetry collection | 4319, 4320 |

The observability stack is not deployed inside Kubernetes.

Prometheus is connected to the Minikube Docker network to enable communication with Kubernetes workloads.

## 6. Application Deployment Flow

The intended deployment workflow is:

1. Build an application container image.
2. Make the image available to Minikube.
3. Configure the application using Helm values.
4. Deploy the application into the applications namespace.
5. Expose the application through a Kubernetes Service.
6. Configure metrics, logs and traces.
7. Monitor the application through the existing observability stack.

## 7. Networking

### Kubernetes internal networking

Applications communicate using Kubernetes Services and DNS.

Example PostgreSQL endpoint:

```text
postgresql.applications.svc.cluster.local:5432
```

### External access

Minikube NodePort Services provide access from the development machine.

PostgreSQL:

```text
192.168.49.2:30432
```

## 8. Storage

Persistent workloads use Kubernetes PersistentVolumeClaims.

Current PostgreSQL storage:

| Property | Value |
|---|---|
| Storage | 2 Gi |
| Access mode | ReadWriteOnce |
| StorageClass | standard |
| PVC | postgresql |

## 9. Directory Structure

```text
platform/
├── applications/
│   ├── charts/
│   │   ├── app/
│   │   └── postgresql/
│   └── releases/
│       └── java-api/
├── deployment/
│   ├── scripts/
│   └── pipelines/
├── documentation/
│   ├── architecture.md
│   └── postgresql.md
└── kubernetes/
    ├── namespaces/
    ├── infrastructure/
    └── applications/
```

## 10. Current Implementation Status

| Component | Status |
|---|---|
| Minikube | Operational |
| Kubernetes namespaces | Created |
| Helm | Installed |
| Generic application Helm chart | Created and validated |
| PostgreSQL Helm chart | Deployed |
| PostgreSQL persistent storage | Tested |
| PostgreSQL NodePort | Operational |
| DBeaver connectivity | Tested |
| Docker observability stack | Operational |
| Prometheus connectivity to Minikube network | Configured |
| Kubernetes workload monitoring | Pending |
| Automated application deployment | Pending |
| CI/CD | Pending |

## 11. Planned Improvements

- Configure Prometheus scraping of Kubernetes workloads.
- Integrate application metrics.
- Configure centralized application logging.
- Integrate distributed tracing.
- Implement PostgreSQL backup and restore.
- Add automated deployment pipelines.
- Introduce GitOps when the deployment workflow is established.
- Add platform monitoring and alerting.

## 12. Design Principles

The platform follows these principles:

- Keep application workloads separate from observability infrastructure.
- Use Helm for repeatable deployments.
- Use namespaces for logical separation.
- Use Kubernetes Services for internal communication.
- Use persistent storage for stateful workloads.
- Prefer reusable configuration over application-specific infrastructure.
- Document components as they are introduced.
