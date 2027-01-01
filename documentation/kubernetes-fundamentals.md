# Kubernetes Fundamentals

## 1. Introduction to Kubernetes

Kubernetes is an open-source container orchestration platform used to deploy, manage, scale, and monitor containerized applications.

When an application is small, we can run it using Docker containers on a single machine. But in real-world applications, there may be hundreds of containers running across multiple machines.

Managing all these containers manually becomes difficult.

For example, an e-commerce application may contain separate services for:
- Frontend
- Product catalog
- Shopping cart
- Payment
- Checkout
- Recommendation
- Database

Each service may run in one or more containers. Kubernetes helps manage these containers automatically.

### Why do we need Kubernetes?

Consider an application running inside a Docker container.

Some problems can occur:

1. The container may crash.
2. The server may run out of resources.
3. Application traffic may increase suddenly.
4. A new application version may need to be deployed.
5. Multiple containers need to communicate with each other.
6. The application needs to remain available during updates.

Docker can run containers, but managing a large number of containers across multiple machines requires an orchestration system.

Kubernetes provides features such as:

- **Container orchestration:** Manages containers across multiple machines.
- **Self-healing:** Restarts failed containers and replaces unhealthy Pods.
- **Scaling:** Increases or decreases application replicas based on requirements.
- **Load balancing:** Distributes traffic across application instances.
- **Service discovery:** Allows applications to find and communicate with other services.
- **Rolling updates:** Deploys new application versions gradually.
- **Rollback:** Allows applications to return to a previous Deployment revision.

## 2. Container Orchestration

Container orchestration means automatically managing the lifecycle of containers.

It includes:

- Deploying containers.
- Starting and stopping containers.
- Managing container failures.
- Scaling application instances.
- Managing networking.
- Distributing workloads across machines.
- Monitoring application health.

### Example

Suppose an e-commerce application receives a large number of requests during a festival sale.

Initially, the application runs three instances.

When traffic increases, additional instances may be required.

Kubernetes can increase the number of application replicas according to the configured scaling policy.

When traffic decreases, Kubernetes can reduce the number of replicas.

This helps maintain application performance while using resources efficiently.

## 3. Kubernetes Architecture

Kubernetes follows a cluster-based architecture.

A Kubernetes cluster consists of:

1. Control Plane
2. Worker Nodes

The Control Plane manages the cluster, while Worker Nodes run application workloads.

### 3.1 Control Plane

The Control Plane is responsible for managing the overall Kubernetes cluster.

It makes decisions about scheduling, maintaining the desired state, and responding to cluster events.

Important Control Plane components:

#### API Server

The API Server is the main communication interface of Kubernetes.

All communication between Kubernetes components generally happens through the API Server.

When we execute a command such as:

```bash
kubectl get pods
```

The kubectl command communicates with the API Server to retrieve information about Pods.

Responsibilities:
- Receives API requests.
- Validates requests.
- Updates cluster state.
- Allows components and users to communicate with Kubernetes.

#### etcd

etcd is a distributed key-value store used by Kubernetes to store cluster configuration and state information.

It stores information such as:
- Cluster configuration.
- Node information.
- Deployment specifications.
- Service configuration.
- Current cluster state.

The Control Plane uses this information to understand the state of the cluster.

#### Scheduler

The Scheduler decides which Worker Node should run a newly created Pod.

It considers factors such as:
- Available CPU.
- Available memory.
- Resource requests.
- Node constraints.
- Scheduling policies.

Example:

If a Pod requires 500 MB of memory, the Scheduler searches for a suitable Worker Node with sufficient available resources.

It then assigns the Pod to that node.

#### Controller Manager

The Controller Manager runs controllers that continuously monitor the cluster.

A controller compares the desired state with the actual state and takes action when they are different.

Example:

Suppose a Deployment requires three Pod replicas.

If one Pod fails, the relevant controller notices that only two replicas are available and works to create another Pod.

### 3.2 Worker Node

Worker Nodes are machines that run application workloads.

A cluster can have multiple Worker Nodes.

Important Worker Node components:

#### Kubelet

Kubelet is an agent that runs on every Worker Node.

It communicates with the API Server and makes sure the Pods assigned to that node are running as expected.

Responsibilities:
- Receives Pod specifications.
- Starts and monitors containers through the container runtime.
- Reports node and Pod status.
- Performs configured health checks.

#### Container Runtime

A container runtime is responsible for running containers.

Examples:
- containerd
- CRI-O

The runtime downloads container images and creates, starts, and stops containers.

**Important:** Modern Kubernetes does not require Docker Engine as its container runtime. Kubernetes commonly uses containerd or CRI-O through the Container Runtime Interface (CRI). Images built using Docker are still usable because they follow compatible image formats.

#### Kube-proxy

Kube-proxy runs on Worker Nodes and implements Service networking using the networking mechanisms available on the node.

It helps direct network traffic to the appropriate application endpoints.

### Kubernetes Architecture Diagram

```text
                 Kubernetes Cluster
                         |
              +----------------------+
              |     Control Plane    |
              |----------------------|
              | API Server           |
              | etcd                 |
              | Scheduler            |
              | Controller Manager   |
              +----------------------+
                         |
              Manages Worker Nodes
                         |
          +--------------+--------------+
          |                             |
  +---------------+             +---------------+
  | Worker Node 1 |             | Worker Node 2 |
  |---------------|             |---------------|
  | Kubelet       |             | Kubelet       |
  | Kube-proxy    |             | Kube-proxy    |
  | Runtime       |             | Runtime       |
  |               |             |               |
  | Pod           |             | Pod           |
  |  Container    |             |  Container    |
  |               |             |               |
  | Pod           |             | Pod           |
  +---------------+             +---------------+
```

## 4. Kubernetes Cluster

A Kubernetes cluster is a group of machines connected together to run containerized applications.

It contains:
- Control Plane components.
- One or more Worker Nodes.
- Networking between cluster components.
- Storage and other supporting resources.

A cluster can be created:
- Locally using Minikube.
- Locally using kind.
- On cloud platforms using managed Kubernetes services.
- On self-managed infrastructure.

### Minikube

Minikube is a tool used to run a local Kubernetes cluster for learning and development.

It allows beginners to practice Kubernetes without requiring cloud infrastructure.

### kind

kind stands for Kubernetes IN Docker.

It runs Kubernetes clusters using Docker containers as nodes.

It is useful for local development and testing.

## 5. Pods

A Pod is the smallest deployable unit in Kubernetes.

Kubernetes does not directly manage individual application containers as its main deployment unit. Instead, it manages Pods.

A Pod contains one or more containers that share certain resources.

Containers inside the same Pod share:
- Network namespace.
- Pod IP address.
- Local network communication through localhost.
- Volumes when configured.

Usually, a Pod contains one main application container.

### Example

Suppose we have a product catalog application.

We can create a Pod containing the product catalog container.

```text
          Product Catalog Pod
          +-------------------+
          |                   |
          |  Product Catalog  |
          |     Container     |
          |                   |
          +-------------------+
```

### Pod YAML Configuration

Kubernetes resources can be defined using YAML files.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: product-catalog-pod
spec:
  containers:
    - name: product-catalog
      image: nginx:latest
      ports:
        - containerPort: 80
```

Explanation:

- `apiVersion`: Specifies the Kubernetes API version.
- `kind`: Defines the resource type.
- `metadata`: Contains the resource name and other identifying information.
- `spec`: Defines the desired configuration.
- `containers`: Lists the containers inside the Pod.
- `name`: Specifies the container name.
- `image`: Specifies the container image.
- `containerPort`: Documents the port the container listens on.

The example uses Nginx to demonstrate Pod configuration. It is not the actual product catalog image from the E-Commerce project.

### Creating a Pod

```bash
kubectl apply -f pod.yaml
```

### Checking Pods

```bash
kubectl get pods
```

### Detailed Pod Information

```bash
kubectl describe pod product-catalog-pod
```

### Viewing Pod Logs

```bash
kubectl logs product-catalog-pod
```

### Deleting a Pod

```bash
kubectl delete pod product-catalog-pod
```

## 6. Deployments

A Deployment is a Kubernetes resource used to manage application Pods.

Creating Pods manually is not practical for production applications.

A Deployment provides:
- Replica management.
- Self-healing through its ReplicaSet.
- Rolling updates.
- Rollbacks.
- Declarative application management.

### Why do we need Deployments?

Suppose an application requires three running instances.

If we create three Pods manually, we must manage their failures and replacements ourselves.

A Deployment maintains the required number of replicas.

If one Pod fails, Kubernetes works to create another Pod to maintain the desired replica count.

### Deployment YAML Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-catalog
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-catalog
  template:
    metadata:
      labels:
        app: product-catalog
    spec:
      containers:
        - name: product-catalog
          image: nginx:latest
          ports:
            - containerPort: 80
```

Explanation:

- `replicas`: Number of desired Pod instances.
- `selector`: Identifies the Pods managed by the Deployment.
- `template`: Defines the Pod configuration.
- `labels`: Identifies the Pods.
- `image`: Container image used by the Pods.

### Creating a Deployment

```bash
kubectl apply -f deployment.yaml
```

### Checking Deployments

```bash
kubectl get deployments
```

### Checking ReplicaSets

```bash
kubectl get replicasets
```

### Scaling a Deployment

```bash
kubectl scale deployment product-catalog --replicas=5
```

This changes the desired number of replicas to five.

### Updating an Image

```bash
kubectl set image deployment/product-catalog product-catalog=nginx:1.27
```

### Checking Rollout Status

```bash
kubectl rollout status deployment/product-catalog
```

### Viewing Rollout History

```bash
kubectl rollout history deployment/product-catalog
```

### Rolling Back a Deployment

```bash
kubectl rollout undo deployment/product-catalog
```

## 7. ReplicaSet

A ReplicaSet ensures that a specified number of identical Pods are running at a given time.

For example, if a ReplicaSet is configured with three replicas, it continuously works to maintain three matching Pods.

A Deployment manages ReplicaSets and provides additional functionality such as rolling updates and rollbacks.

Relationship:

```text
Deployment
    |
    v
ReplicaSet
    |
    +------ Pod 1
    |
    +------ Pod 2
    |
    +------ Pod 3
```

In normal application deployments, we usually create and manage Deployments rather than creating ReplicaSets directly.

## 8. Kubernetes Services

Pods are temporary resources.

A Pod can be deleted and recreated, and its IP address may change.

Therefore, applications need a stable way to communicate with Pods.

A Service provides a stable network endpoint for accessing a group of Pods.

### Why do we need Services?

Suppose three product catalog Pods are running.

Their individual IP addresses may change when Pods are recreated.

Instead of connecting directly to individual Pod IP addresses, another application can communicate with a Service.

The Service routes traffic to matching healthy endpoints.

### Types of Kubernetes Services

#### 8.1 ClusterIP

ClusterIP is the default Service type.

It exposes an application inside the Kubernetes cluster.

It is commonly used for communication between internal microservices.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-catalog-service
spec:
  type: ClusterIP
  selector:
    app: product-catalog
  ports:
    - port: 80
      targetPort: 80
```

Here:
- `port` is the port exposed by the Service.
- `targetPort` is the port on the selected Pods.
- `selector` identifies the Pods receiving traffic.

#### 8.2 NodePort

NodePort exposes a Service through a port on each eligible node.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-catalog-service
spec:
  type: NodePort
  selector:
    app: product-catalog
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

The NodePort range is normally 30000–32767.

Traffic can reach the Service using a node's address and the assigned NodePort, subject to networking and firewall configuration.

#### 8.3 LoadBalancer

LoadBalancer exposes a Service through an external load balancer, when supported by the infrastructure.

It is commonly used in cloud environments.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-catalog-service
spec:
  type: LoadBalancer
  selector:
    app: product-catalog
  ports:
    - port: 80
      targetPort: 80
```

A cloud provider or configured load-balancer implementation provisions the external endpoint.

### Service Comparison

| Service type | Purpose |
|---|---|
| ClusterIP | Internal cluster communication |
| NodePort | Exposes the Service through a node port |
| LoadBalancer | Exposes the Service through an external load balancer |

## 9. Labels and Selectors

Labels are key-value pairs attached to Kubernetes resources.

They help organize and identify resources.

Example:

```yaml
metadata:
  labels:
    app: product-catalog
    environment: development
```

A selector is used to identify resources with matching labels.

For example, a Service can select Pods with:

```yaml
selector:
  app: product-catalog
```

This means the Service sends traffic to Pods matching that label.

Labels are important because Deployments, ReplicaSets, and Services use selectors to identify related resources.

## 10. Namespaces

A Namespace provides a way to logically separate resources inside a Kubernetes cluster.

It is useful when multiple teams or applications share the same cluster.

Examples of namespaces:

- default
- kube-system
- kube-public
- kube-node-lease

Applications can also have custom namespaces.

### Creating a Namespace

```bash
kubectl create namespace ecommerce
```

### Listing Namespaces

```bash
kubectl get namespaces
```

### Deploying an Application into a Namespace

```bash
kubectl apply -f deployment.yaml -n ecommerce
```

### Viewing Pods in a Namespace

```bash
kubectl get pods -n ecommerce
```

### Viewing Resources Across All Namespaces

```bash
kubectl get pods --all-namespaces
```

Namespaces help organize resources, but they are not a complete security boundary by themselves. Access control and network policies may also be required.

## 11. ConfigMaps

A ConfigMap stores non-sensitive application configuration separately from container images.

Instead of hardcoding configuration inside an application image, we can store configuration in a ConfigMap.

Examples:
- Application environment.
- Service URLs.
- Feature settings.
- Application configuration values.

### Creating a ConfigMap

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=development \
  --from-literal=LOG_LEVEL=info
```

### Viewing ConfigMaps

```bash
kubectl get configmaps
```

### ConfigMap YAML Example

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: development
  LOG_LEVEL: info
```

### Using a ConfigMap in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: nginx
      image: nginx:latest
      envFrom:
        - configMapRef:
            name: app-config
```

The configuration values become environment variables inside the container.

## 12. Secrets

A Secret stores sensitive configuration information.

Examples:
- Database passwords.
- API tokens.
- Authentication credentials.
- TLS certificates.

Secrets help separate sensitive values from application images and ordinary configuration.

### Creating a Secret

```bash
kubectl create secret generic db-secret \
  --from-literal=DB_USERNAME=admin \
  --from-literal=DB_PASSWORD=example-password
```

### Viewing Secrets

```bash
kubectl get secrets
```

### Using a Secret in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
    - name: nginx
      image: nginx:latest
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_PASSWORD
```

**Important security point:** Kubernetes Secret values are base64-encoded, not automatically encrypted just because they are stored as Secrets. Production clusters should use encryption at rest, appropriate RBAC permissions, and secure secret-management practices.

Never commit real passwords or tokens to GitHub.

## 13. Kubernetes Storage

Containers are generally designed to be replaceable.

Data stored only inside a container's writable filesystem may be lost when the container is replaced.

Kubernetes provides storage resources to manage persistent application data.

### 13.1 Volumes

A Volume provides storage that can be accessed by containers in a Pod.

Different volume types have different lifecycles and storage characteristics.

For example, an `emptyDir` volume is created when a Pod is assigned to a node and is removed when the Pod is removed.

### 13.2 PersistentVolume (PV)

A PersistentVolume is a storage resource available to the Kubernetes cluster.

It can represent storage provided by a cloud provider, a storage system, or another supported backend.

### 13.3 PersistentVolumeClaim (PVC)

A PersistentVolumeClaim is a request for storage made by an application.

The PVC requests storage capacity and access characteristics.

Kubernetes can bind a PVC to a suitable PersistentVolume.

### Relationship

```text
Application Pod
      |
      v
PersistentVolumeClaim
      |
      v
PersistentVolume
      |
      v
Actual Storage
```

### 13.4 StorageClass

A StorageClass defines how storage can be dynamically provisioned.

When a PVC requests storage using a StorageClass, Kubernetes can ask the configured provisioner to create suitable storage.

This reduces the need to manually create every PersistentVolume.

## 14. Kubernetes Networking

Networking allows Pods, Services, and external clients to communicate.

Important networking concepts:

### Pod Networking

Each Pod receives its own IP address.

Pods can communicate with other Pods using the cluster networking system.

### Service Networking

Services provide stable endpoints for accessing groups of Pods.

They help applications communicate without depending on temporary Pod IP addresses.

### Ingress

Ingress manages external HTTP and HTTPS access to Services inside the cluster.

It can provide:
- Host-based routing.
- Path-based routing.
- TLS termination.
- Centralized external HTTP/HTTPS access.

Ingress requires an Ingress Controller to implement its rules.

### Ingress Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ecommerce-ingress
spec:
  rules:
    - host: ecommerce.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

This example routes HTTP requests for `ecommerce.local` to the `frontend-service`.

An Ingress resource alone does not provide traffic routing. A compatible Ingress Controller must be installed and configured.

### Ingress vs Service

| Service | Ingress |
|---|---|
| Provides a stable endpoint for Pods | Manages external HTTP/HTTPS routing |
| Supports internal communication | Supports host and path-based routing |
| Can use ClusterIP, NodePort, LoadBalancer | Requires an Ingress Controller |

## 15. Health Checks and Probes

Kubernetes uses probes to understand whether an application is healthy.

There are three important types.

### 15.1 Liveness Probe

A Liveness Probe checks whether a container is still functioning.

If the check repeatedly fails, Kubernetes restarts the container.

### 15.2 Readiness Probe

A Readiness Probe checks whether a container is ready to receive traffic.

If it fails, the Pod is removed from the ready Service endpoints until it becomes ready again.

### 15.3 Startup Probe

A Startup Probe checks whether an application has successfully started.

It is useful for applications that require more time to initialize.

### Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: health-check-demo
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
```

The example checks the Nginx HTTP endpoint to determine container health and readiness.

## 16. Resource Requests and Limits

Applications consume CPU and memory.

Kubernetes allows us to define resource requests and limits for containers.

### Resource Requests

A request specifies the amount of CPU or memory that Kubernetes should consider when scheduling a Pod.

### Resource Limits

A limit specifies the maximum amount of a resource a container is allowed to use.

Example:

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "250m"
  limits:
    memory: "256Mi"
    cpu: "500m"
```

Explanation:

- `128Mi`: Requested memory.
- `250m`: Requested CPU, equal to 0.25 CPU cores.
- `256Mi`: Memory limit.
- `500m`: CPU limit, equal to 0.5 CPU cores.

If a container exceeds its memory limit, it may be terminated with an out-of-memory error.

CPU usage is generally throttled when the container reaches its CPU limit.

Resource requests and limits help prevent one application from consuming all available cluster resources.

## 17. Scaling in Kubernetes

Scaling means increasing or decreasing the number of application instances or the resources available to an application.

Kubernetes supports different scaling approaches.

### 17.1 Manual Scaling

We can manually change the number of replicas.

```bash
kubectl scale deployment product-catalog --replicas=5
```

This changes the desired replica count to five.

### 17.2 Horizontal Pod Autoscaler (HPA)

HPA automatically adjusts the number of Pod replicas based on observed metrics.

For example, it can scale an application when CPU utilization increases.

Example:

```bash
kubectl autoscale deployment product-catalog \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

This example configures a target average CPU utilization of 70%, with a minimum of two and maximum of ten replicas.

HPA requires an appropriate metrics source, commonly Metrics Server for basic resource metrics.

### 17.3 Vertical Pod Autoscaler (VPA)

VPA helps recommend or adjust CPU and memory requests for containers based on observed usage.

Its behavior depends on the configured mode and installation.

### Horizontal vs Vertical Scaling

| Horizontal scaling | Vertical scaling |
|---|---|
| Adds or removes Pod replicas | Changes CPU or memory allocation |
| Handles more instances | Gives an instance more or fewer resources |
| Used by HPA | Supported by VPA |

## 18. Rolling Updates and Rollbacks

Applications need updates when new features, bug fixes, or security patches are released.

Kubernetes Deployments support rolling updates.

A rolling update gradually replaces old Pods with new Pods.

This reduces the need to stop the entire application during deployment.

### Updating an Application

```bash
kubectl set image deployment/product-catalog \
  product-catalog=nginx:1.27
```

### Checking Deployment Status

```bash
kubectl rollout status deployment/product-catalog
```

### Checking Revision History

```bash
kubectl rollout history deployment/product-catalog
```

### Rollback

```bash
kubectl rollout undo deployment/product-catalog
```

Rollback restores a previous Deployment revision.

The actual availability during updates depends on replica counts, readiness checks, and Deployment strategy configuration.

## 19. StatefulSets and DaemonSets

Kubernetes provides different workload resources for different application requirements.

### 19.1 StatefulSet

A StatefulSet manages stateful applications that require stable identities and storage associations.

Examples:
- Databases.
- Distributed databases.
- Stateful distributed systems.

Important characteristics:
- Stable Pod identities.
- Predictable Pod naming.
- Ordered deployment and termination behavior.
- Persistent storage associations when configured.

A Deployment is usually appropriate for stateless applications, while StatefulSets are designed for workloads that require stable identity.

### 19.2 DaemonSet

A DaemonSet ensures that a Pod runs on each selected node, according to its scheduling rules.

Common uses:
- Log collection agents.
- Monitoring agents.
- Node-level networking components.
- Security agents.

Example:

If a cluster has five eligible Worker Nodes, a DaemonSet can maintain one agent Pod on each of those nodes.

## 20. Jobs and CronJobs

Kubernetes supports workloads that run until a task completes.

### 20.1 Job

A Job creates Pods that perform a task and finish successfully.

Examples:
- Database migration.
- Data processing.
- Batch operations.
- One-time maintenance tasks.

### 20.2 CronJob

A CronJob creates Jobs on a scheduled basis.

Examples:
- Daily database backup.
- Periodic cleanup.
- Scheduled report generation.

CronJobs use cron expressions to define schedules.

Example:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-cleanup
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: cleanup
              image: busybox:latest
              command:
                - /bin/sh
                - -c
                - echo "Running cleanup task"
          restartPolicy: OnFailure
```

The example schedules a task daily at 2:00 AM according to the cluster controller's time configuration.

## 21. RBAC in Kubernetes

RBAC stands for Role-Based Access Control.

It controls what users and service accounts are allowed to do inside a Kubernetes cluster.

RBAC helps implement the principle of least privilege.

Important RBAC resources:

- **Role:** Defines permissions within a specific namespace.
- **ClusterRole:** Defines permissions at cluster scope or reusable permissions.
- **RoleBinding:** Grants a Role or ClusterRole to subjects within a namespace.
- **ClusterRoleBinding:** Grants a ClusterRole at cluster scope.

Example:

A developer may be allowed to view Pods but not delete Deployments.

RBAC can enforce these permissions.

## 22. Helm

Helm is a package manager for Kubernetes.

It helps install, configure, upgrade, and manage Kubernetes applications using Helm Charts.

A Helm Chart contains templates and configuration files required to deploy an application.

Without Helm, we may need to maintain multiple YAML files manually.

Helm allows us to package and reuse these configurations.

Important Helm commands:

```bash
helm version
```

Checks the installed Helm version.

```bash
helm list
```

Lists Helm releases.

```bash
helm install my-app ./my-chart
```

Installs a chart.

```bash
helm upgrade my-app ./my-chart
```

Upgrades an existing release.

```bash
helm uninstall my-app
```

Uninstalls a release.

Helm is useful when deploying complex applications that contain multiple Kubernetes resources.

## 23. kubectl – Kubernetes Command-Line Tool

kubectl is the command-line tool used to communicate with a Kubernetes cluster.

It allows developers and administrators to create, inspect, update, and delete Kubernetes resources.

### Important kubectl Commands

**Cluster information**

```bash
kubectl cluster-info
kubectl get nodes
kubectl version
```

**Pods**

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs -f <pod-name>
kubectl delete pod <pod-name>
```

**Deployments**

```bash
kubectl get deployments
kubectl describe deployment <deployment-name>
kubectl scale deployment <deployment-name> --replicas=3
kubectl rollout status deployment <deployment-name>
kubectl rollout undo deployment <deployment-name>
```

**Services**

```bash
kubectl get services
kubectl describe service <service-name>
```

**Namespaces**

```bash
kubectl get namespaces
kubectl create namespace development
kubectl get pods -n development
```

**Apply and delete YAML**

```bash
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
```

**Debugging**

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl top nodes
kubectl top pods
kubectl exec -it <pod-name> -- /bin/sh
```

Note: `kubectl top` requires a working metrics source such as Metrics Server.

## 24. Common Kubernetes Pod States

When troubleshooting applications, it is important to understand Pod states.

| Status | Meaning |
|---|---|
| Pending | Pod has not yet been scheduled or fully started |
| Running | Pod is assigned to a node and its containers are running or starting |
| Succeeded | All containers completed successfully |
| Failed | All containers terminated and at least one failed |
| Unknown | Kubernetes cannot determine the Pod state |

Some frequently seen container states and conditions:

### CrashLoopBackOff

A container repeatedly crashes and Kubernetes waits before trying to restart it again.

Possible reasons:
- Application error.
- Incorrect configuration.
- Missing environment variables.
- Incorrect startup command.
- Application dependency failure.

### ImagePullBackOff

Kubernetes cannot successfully pull the requested container image.

Possible reasons:
- Incorrect image name.
- Invalid image tag.
- Private registry authentication failure.
- Network problems.

### ErrImagePull

An image pull attempt has failed.

### OOMKilled

A container was terminated because it exceeded its memory limit or was killed by the operating system due to memory pressure.

### ContainerCreating

Kubernetes is preparing the container.

This can involve:
- Pulling an image.
- Setting up networking.
- Mounting volumes.

## 25. Kubernetes Troubleshooting

Troubleshooting is an important responsibility in real-world DevOps work.

### Step 1: Check Pods

```bash
kubectl get pods -o wide
```

Check whether Pods are running, pending, or restarting.

### Step 2: Describe the Pod

```bash
kubectl describe pod <pod-name>
```

This displays:
- Pod configuration.
- Node assignment.
- Container states.
- Events.
- Scheduling information.

### Step 3: Check Logs

```bash
kubectl logs <pod-name>
```

If a container restarted, inspect its previous logs:

```bash
kubectl logs <pod-name> --previous
```

### Step 4: Check Services

```bash
kubectl get services
```

Verify that the Service exists and exposes the expected port.

### Step 5: Check Endpoints

```bash
kubectl get endpoints
```

Or:

```bash
kubectl get endpointslices
```

Verify that the Service has the expected backend endpoints.

### Step 6: Check Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Events often explain scheduling, image pulling, volume mounting, and container startup failures.

### Step 7: Check Resource Usage

```bash
kubectl top nodes
kubectl top pods
```

Use these commands to investigate CPU and memory usage when metrics are available.

### Example Troubleshooting Scenario

Suppose the product catalog application is not accessible.

A practical investigation could be:

1. Run `kubectl get pods` to check Pod status.
2. Run `kubectl describe pod` to inspect failures and events.
3. Run `kubectl logs` to inspect application errors.
4. Run `kubectl get services` to verify Service configuration.
5. Run `kubectl get endpointslices` to check whether the Service has backend Pods.
6. Check labels and selectors if endpoints are missing.
7. Check readiness probes and application ports.
8. Fix the underlying problem and verify that the application becomes healthy.

## 26. Kubernetes and Microservices Architecture

Microservices architecture divides an application into smaller independent services.

For example, an e-commerce application can contain:

- Frontend service.
- Product catalog service.
- Cart service.
- Payment service.
- Checkout service.
- Recommendation service.

Each microservice can be packaged into a container and deployed as a Kubernetes workload.

Kubernetes helps manage these workloads.

A simplified architecture:

```text
                 External User
                       |
                       v
                 Ingress
                       |
                       v
                Frontend Service
                       |
                       v
                 Frontend Pods
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Product    Cart     Checkout
          Service   Service    Service
             |         |         |
             v         v         v
          Product    Cart     Payment
           Pods      Pods      Service
```

Each Service provides a stable endpoint for communication with its corresponding Pods.

Actual microservice communication also depends on application configuration, authentication, networking, and dependency availability.

## 27. Docker vs Kubernetes

Docker and Kubernetes are related technologies, but they solve different problems.

| Docker | Kubernetes |
|---|---|
| Builds and runs containers | Orchestrates containerized workloads |
| Provides Docker Engine and related tooling | Provides cluster management |
| Uses Dockerfiles to build images | Uses YAML manifests to define resources |
| Can run containers on a machine | Manages workloads across cluster nodes |
| Supports container networking and volumes | Provides cluster networking and storage orchestration |
| Useful for packaging and local development | Useful for deployment and management at scale |

Docker is commonly used to build application images.

Kubernetes manages application workloads using container images.

## 28. Important Kubernetes Best Practices

1. Use Deployments for stateless application workloads.
2. Define CPU and memory requests and limits.
3. Configure readiness and liveness probes appropriately.
4. Store non-sensitive configuration in ConfigMaps.
5. Store sensitive configuration in Secrets or an external secret-management system.
6. Never commit credentials to source control.
7. Use meaningful labels and namespaces.
8. Avoid using the `latest` image tag for controlled production deployments.
9. Configure RBAC with least privilege.
10. Use persistent storage for data that must survive Pod replacement.
11. Monitor logs, events, resource usage, and application health.
12. Use rolling updates and verify rollout status.
13. Keep Kubernetes manifests in version control.
14. Use resource quotas and limits where appropriate.
15. Test application changes before deploying them to production.

## 29. Practical Kubernetes Learning Workflow

The following commands can be practiced on a local Kubernetes cluster using Minikube or kind.

### Step 1: Start Minikube

```bash
minikube start
```

### Step 2: Verify the Cluster

```bash
kubectl cluster-info
kubectl get nodes
```

### Step 3: Create a Deployment

```bash
kubectl create deployment nginx-demo --image=nginx
```

### Step 4: Check the Deployment

```bash
kubectl get deployments
kubectl get pods
```

### Step 5: Expose the Deployment

```bash
kubectl expose deployment nginx-demo \
  --type=NodePort \
  --port=80
```

### Step 6: Check the Service

```bash
kubectl get services
```

### Step 7: Scale the Deployment

```bash
kubectl scale deployment nginx-demo --replicas=3
```

### Step 8: Verify the Replicas

```bash
kubectl get pods
```

### Step 9: Inspect the Deployment

```bash
kubectl describe deployment nginx-demo
```

### Step 10: Clean Up

```bash
kubectl delete service nginx-demo
kubectl delete deployment nginx-demo
```

This practice helps understand how Kubernetes creates, exposes, scales, and manages application workloads.

## 30. Key Learnings

After learning Kubernetes fundamentals, the important concepts to understand are:

- Kubernetes is a container orchestration platform.
- A cluster consists of a Control Plane and Worker Nodes.
- The API Server is the main communication interface.
- etcd stores cluster state.
- The Scheduler assigns Pods to suitable nodes.
- Kubelet manages Pods on Worker Nodes.
- A Pod is the smallest deployable unit.
- Deployments manage application Pods.
- ReplicaSets maintain the desired number of replicas.
- Services provide stable networking for Pods.
- ConfigMaps store non-sensitive configuration.
- Secrets are used for sensitive configuration.
- PersistentVolumes and PersistentVolumeClaims manage persistent storage.
- Ingress manages external HTTP/HTTPS routing through an Ingress Controller.
- Probes help monitor application health and readiness.
- HPA supports automatic horizontal scaling.
- RBAC controls access to cluster resources.
- Helm packages and manages Kubernetes applications.
- kubectl is the primary command-line tool for interacting with Kubernetes.

## 31. Kubernetes Interview Questions and Answers

### 1. What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

### 2. Why is Kubernetes required when Docker is available?

Docker helps build and run containers. Kubernetes manages containerized workloads across a cluster and provides features such as scaling, self-healing, service discovery, and rolling updates.

### 3. What is a Kubernetes cluster?

A Kubernetes cluster is a group of machines consisting of a Control Plane and Worker Nodes that work together to run containerized applications.

### 4. What is the Control Plane?

The Control Plane manages the Kubernetes cluster. Its components include the API Server, etcd, Scheduler, and Controller Manager.

### 5. What is the role of the API Server?

The API Server is the main communication interface of Kubernetes. It receives and processes requests from kubectl and other cluster components.

### 6. What is etcd?

etcd is a distributed key-value store that stores Kubernetes cluster state and configuration information.

### 7. What is the role of the Scheduler?

The Scheduler selects a suitable Worker Node for newly created Pods based on resource availability and scheduling constraints.

### 8. What is Kubelet?

Kubelet is an agent running on each Worker Node. It ensures that Pods assigned to that node are running according to their specifications.

### 9. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and can share storage volumes.

### 10. What is a Deployment?

A Deployment manages application Pods and provides replica management, rolling updates, and rollbacks.

### 11. What is a ReplicaSet?

A ReplicaSet ensures that a specified number of matching Pod replicas are running.

### 12. What is the difference between a Pod and a Deployment?

A Pod represents a running workload unit. A Deployment manages Pods through ReplicaSets and maintains the desired number of replicas.

### 13. Why do we need Kubernetes Services?

Pods can be recreated with different IP addresses. Services provide stable network endpoints for accessing Pods.

### 14. What are the types of Kubernetes Services?

The main Service types are ClusterIP, NodePort, and LoadBalancer.

### 15. What is ClusterIP?

ClusterIP exposes a Service within the Kubernetes cluster and is the default Service type.

### 16. What is NodePort?

NodePort exposes a Service through a port on each eligible cluster node.

### 17. What is LoadBalancer?

LoadBalancer exposes a Service through an external load balancer when the infrastructure supports it.

### 18. What is a Namespace?

A Namespace logically separates Kubernetes resources within a cluster.

### 19. What is a ConfigMap?

A ConfigMap stores non-sensitive application configuration separately from container images.

### 20. What is a Secret?

A Secret stores sensitive configuration information such as passwords, tokens, and certificates. Proper access control and encryption are still required.

### 21. What is the difference between ConfigMap and Secret?

ConfigMaps are intended for non-sensitive configuration, while Secrets are intended for sensitive configuration.

### 22. What is PersistentVolume?

A PersistentVolume is a storage resource available to a Kubernetes cluster.

### 23. What is PersistentVolumeClaim?

A PersistentVolumeClaim is a request for storage made by an application.

### 24. What is Ingress?

Ingress is a Kubernetes resource used to define external HTTP and HTTPS routing rules to Services. It requires an Ingress Controller.

### 25. What is the difference between Liveness and Readiness Probes?

A Liveness Probe checks whether a container should be restarted. A Readiness Probe checks whether the application is ready to receive traffic.

### 26. What is Horizontal Pod Autoscaler?

HPA automatically increases or decreases the number of Pod replicas based on observed metrics and configured scaling rules.

### 27. What is a rolling update?

A rolling update gradually replaces old application Pods with new Pods without requiring the entire application to be stopped.

### 28. What is a rollback?

A rollback restores an earlier Deployment revision when a new application version causes problems.

### 29. What is a StatefulSet?

A StatefulSet manages stateful applications that require stable identities and storage associations.

### 30. What is a DaemonSet?

A DaemonSet ensures that a Pod runs on each selected node, according to its scheduling rules.

### 31. What is a Job?

A Job manages Pods that perform a task and complete successfully.

### 32. What is a CronJob?

A CronJob creates Jobs according to a defined schedule.

### 33. What is RBAC?

RBAC stands for Role-Based Access Control. It manages permissions for users and service accounts in Kubernetes.

### 34. What is Helm?

Helm is a Kubernetes package manager used to install, configure, upgrade, and manage applications using Charts.

### 35. What is kubectl?

kubectl is the command-line tool used to interact with a Kubernetes cluster.

### 36. What is CrashLoopBackOff?

CrashLoopBackOff means a container repeatedly crashes and Kubernetes is waiting before attempting another restart.

### 37. What is ImagePullBackOff?

ImagePullBackOff occurs when Kubernetes repeatedly fails to pull a requested container image.

### 38. What is OOMKilled?

OOMKilled means a container was terminated because it exceeded its memory limit or was killed due to memory pressure.

### 39. What is the difference between Docker and Kubernetes?

Docker is used to build and run containers, while Kubernetes orchestrates containerized workloads across a cluster.

### 40. What happens when a Pod crashes?

If the Pod is managed by a Deployment, its ReplicaSet works to maintain the desired number of replicas by creating a replacement Pod. If a container inside a Pod crashes, its restart behavior depends on the Pod's restart policy.

---

**End of Kubernetes Fundamentals**

**Next documentation:** `kubernetes-in-ecommerce-project.md` – applying these Kubernetes concepts to the actual E-Commerce application, including Deployments, Services, configuration, storage, and application communication.