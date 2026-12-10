# Application Deployment Runbook

## 1. Purpose

This runbook describes the standard procedure for creating, containerizing and deploying a new application to the platform's Kubernetes cluster.

The platform uses:

- Minikube for local Kubernetes.
- Helm for application deployments.
- A generic Helm chart shared between applications.
- Separate release configurations for each application.
- NodePort services for external access.

Application source code is kept separate from the platform repository.

## 2. Repository Structure

The platform repository follows this structure:

```text
platform/
├── applications/
│   ├── charts/
│   │   └── app/
│   └── releases/
│       ├── platform-api/
│       │   └── values.yaml
│       └── <new-application>/
│           └── values.yaml
├── documentation/
├── deployment/
└── kubernetes/
```

Application source code is stored separately:

```text
~/IdeaProjects/
├── platform-api/
└── <new-application>/
```

## 3. Create a New Application

Create the application using the appropriate framework.

Example: Quarkus application.

```bash
cd ~/IdeaProjects

mvn io.quarkus.platform:quarkus-maven-plugin:3.15.7:create \
  -DprojectGroupId=dk.platform \
  -DprojectArtifactId=new-api \
  -DplatformVersion=3.15.7 \
  -DjavaVersion=17 \
  -DclassName="dk.platform.GreetingResource" \
  -Dpath="/api/hello" \
  -Dextensions="rest-jackson,smallrye-health,micrometer-registry-prometheus"
```

Enter the project:

```bash
cd new-api
```

## 4. Configure the Application

Configure the HTTP port in:

`src/main/resources/application.properties`

Example:

```properties
quarkus.http.port=8084
quarkus.http.host=0.0.0.0

quarkus.smallrye-health.root-path=/q/health

quarkus.micrometer.export.prometheus.enabled=true
```

Each application must use its own port configuration.

## 5. Build the Application

Build the application:

```bash
./mvnw clean package -DskipTests
```

Verify that the build completes successfully.

## 6. Build the Container Image

Build the application image directly into Minikube.

```bash
minikube image build \
  -t new-api:1.0.0 \
  -f src/main/docker/Dockerfile.jvm .
```

The image is now available to Kubernetes without pushing it to an external registry.

## 7. Create Helm Release Configuration

Return to the platform repository:

```bash
cd ~/platform
```

Create a release directory:

```bash
mkdir -p applications/releases/new-api
```

Create the values file:

```bash
nano applications/releases/new-api/values.yaml
```

Example configuration:

```yaml
replicaCount: 1

image:
  repository: new-api
  tag: "1.0.0"
  pullPolicy: IfNotPresent

containerPort: 8084

service:
  type: NodePort
  port: 8084
  nodePort: 30084

env:
  - name: QUARKUS_PROFILE
    value: prod

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi

livenessProbe:
  httpGet:
    path: /q/health/live
    port: http

readinessProbe:
  httpGet:
    path: /q/health/ready
    port: http
```

Choose a unique NodePort for each application.

If the application needs PostgreSQL, configure the database environment variables as well.

## 8. Deploy with Helm

Deploy the application:

```bash
helm upgrade --install new-api \
  applications/charts/app \
  -n applications \
  -f applications/releases/new-api/values.yaml
```

Helm will create or update the Kubernetes resources.

## 9. Verify Deployment

Check the pods:

```bash
kubectl get pods -n applications
```

Check the services:

```bash
kubectl get services -n applications
```

Check application logs:

```bash
kubectl logs -n applications deployment/new-api-app
```

Check rollout status:

```bash
kubectl rollout status deployment/new-api-app -n applications
```

The pod should reach:

```text
READY   STATUS
1/1     Running
```

## 10. Access the Application

Applications are exposed through Minikube NodePort.

Example:

```text
http://192.168.49.2:30084
```

Health endpoints:

```text
/q/health
/q/health/live
/q/health/ready
```

Prometheus metrics:

```text
/q/metrics
```

## 11. Updating an Existing Application

After changing application code:

Build the application:

```bash
./mvnw clean package -DskipTests
```

Build a new image version:

```bash
minikube image build \
  -t new-api:1.0.1 \
  -f src/main/docker/Dockerfile.jvm .
```

Update the image tag in:

`applications/releases/new-api/values.yaml`

Deploy the new version:

```bash
helm upgrade new-api \
  applications/charts/app \
  -n applications \
  -f applications/releases/new-api/values.yaml
```

Verify:

```bash
kubectl rollout status deployment/new-api-app -n applications
```

## 12. Rollback

List Helm revisions:

```bash
helm history new-api -n applications
```

Rollback to a previous revision:

```bash
helm rollback new-api 1 -n applications
```

## 13. Remove an Application

Uninstall the Helm release:

```bash
helm uninstall new-api -n applications
```

This removes the Kubernetes resources managed by the Helm release.

It does not delete the application source code or release configuration.

---

## Operational Standards

1. Keep application source code outside the platform repository.
2. Use the shared generic Helm chart.
3. Maintain a separate values.yaml for every application.
4. Use unique image tags for application versions.
5. Use unique NodePorts for externally exposed applications.
6. Configure health checks for every application.
7. Define CPU and memory requests and limits.
8. Verify deployment health after every release.
9. Keep deployment configuration version-controlled.
10. Never store production credentials directly in values.yaml.
