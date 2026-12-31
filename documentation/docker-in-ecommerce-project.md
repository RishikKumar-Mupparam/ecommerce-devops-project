# Docker Implementation in the E-Commerce Project

## 1. Introduction to Docker

Docker is an open-source containerization platform used to develop, package, deploy, and run applications inside containers.

A container contains an application along with the dependencies, libraries, runtime, and configuration required to execute it.

In traditional application deployment, developers install programming languages, libraries, frameworks, and other dependencies directly on the operating system. This can cause problems when an application works on one machine but fails on another due to differences in software versions or configurations.

Docker solves this problem by packaging the application and its dependencies into a standardized unit called a container.

For example, suppose an application requires Node.js 20 and a particular set of dependencies. Instead of manually installing the same environment on every machine, we can create a Docker image containing the required environment and run containers from that image.

### Why Docker is required in an E-Commerce application

An E-Commerce application contains multiple components, such as frontend, product catalog, shopping cart, checkout, payment, shipping, and databases.

Each component may have different runtime requirements and dependencies.

Managing all these components manually can become difficult.

Docker helps us:

- Package each application service independently.
- Maintain consistent environments.
- Reduce dependency conflicts.
- Start and stop services easily.
- Isolate application processes.
- Simplify application deployment.
- Reproduce the same environment across development and testing systems.

In our E-Commerce project, Docker is used to package and run the application's microservices as containers. Docker Compose helps define and manage these multiple services together.

---

## 2. Understanding Containerization

Containerization is the process of packaging an application and its dependencies into an isolated execution environment called a container.

A container shares the host operating system's kernel but maintains isolation from other containers.

For example, consider two applications:

- Application A requires Node.js.
- Application B requires Python.

Without containerization, installing and managing their dependencies on the same machine may create conflicts.

With Docker, each application can run inside its own container with its required runtime and dependencies.

### How containerization works

1. A developer writes application code.
2. A Dockerfile defines the application environment.
3. Docker builds an image using the Dockerfile.
4. A container is created from that image.
5. The container executes the application in an isolated environment.

### Containers vs Virtual Machines

Virtual machines and containers both provide isolation, but they use different approaches.

A virtual machine includes a complete guest operating system along with the application and its dependencies. It runs using a hypervisor.

A container shares the host operating system kernel and isolates application processes using operating-system features.

| Feature | Virtual Machine | Container |
|---|---|---|
| Operating system | Separate guest OS | Shares host kernel |
| Size | Generally larger | Generally smaller |
| Startup | Usually slower | Usually faster |
| Resource usage | Higher overhead | Lower overhead |
| Isolation | Virtualized hardware and OS | OS-level isolation |
| Portability | Portable as a VM image | Portable as a container image |

### Container isolation

Docker uses Linux kernel features to isolate container processes.

Two important technologies are:

**Namespaces:** Namespaces isolate system resources such as process IDs, network interfaces, hostnames, and mount points.

**Control Groups (cgroups):** Control groups manage and limit resource usage such as CPU and memory.

For example, one container can be restricted to use a particular amount of memory so that it does not consume all the available resources on the host.

---

## 3. Docker Architecture

Docker follows a client-server architecture.

The developer interacts with Docker through the Docker Client. The client communicates with the Docker Daemon using the Docker API.

The Docker Daemon manages images, containers, networks, and volumes.

### Main components

**Docker Client**

The Docker Client is the command-line interface used to interact with Docker.

Examples:

```bash
docker build
docker pull
docker run
docker ps
docker stop
```

When we execute these commands, the Docker Client sends requests to the Docker Daemon.

**Docker Daemon**

The Docker Daemon is a background service called `dockerd`.

It manages Docker objects such as:

- Images
- Containers
- Networks
- Volumes

**Docker Host**

The Docker Host is the machine on which Docker containers execute.

It provides the resources required to run containers, including CPU, memory, storage, and networking.

**Docker Registry**

A Docker Registry stores and distributes Docker images.

Docker Hub is a commonly used public registry.

Developers can download existing images or upload their own images to a registry.

**Docker Image**

A Docker Image is a read-only template containing the application and everything required to run it.

**Docker Container**

A Docker Container is an instance of a Docker Image. It provides an isolated environment in which the application executes.

### Docker architecture workflow

```text
           Developer
               |
               v
          Docker Client
               |
               | Docker API
               v
          Docker Daemon
               |
       +-------+-------+
       |       |       |
       v       v       v
    Images  Containers Networks
       |
       v
 Docker Registry
```

---

## 4. Docker Images

A Docker Image is a read-only package used to create containers.

It contains the application code, runtime, libraries, dependencies, and configuration required to run an application.

For example, an image can contain a Node.js application along with Node.js runtime and its installed dependencies.

### Image layers

Docker images are built using multiple layers.

Each Dockerfile instruction that changes the image filesystem can create a new layer.

For example:

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Docker builds this image using the base image and the filesystem changes introduced by subsequent instructions.

One major advantage of image layers is caching. When an instruction and its inputs have not changed, Docker may reuse the previously built layer instead of executing the instruction again.

This helps reduce build time.

### Pulling an image

```bash
docker pull nginx:latest
```

This downloads the Nginx image from the configured registry.

### Listing images

```bash
docker images
```

This displays images available on the local Docker host.

### Building an image

```bash
docker build -t ecommerce-frontend:v1 .
```

Explanation:

- `docker build` builds the image.
- `-t` assigns a name and tag.
- `ecommerce-frontend` is the image name.
- `v1` is the version tag.
- `.` represents the current build context.

### Tagging an image

```bash
docker tag ecommerce-frontend:v1 username/ecommerce-frontend:v1
```

This creates another tag for the image, commonly used before pushing it to a registry.

### Pushing an image

```bash
docker push username/ecommerce-frontend:v1
```

This uploads the image to the configured registry after authentication.

---

## 5. Dockerfile

A Dockerfile is a text file containing instructions that Docker uses to build an image.

It describes the environment and steps required to package an application.

### Important Dockerfile instructions

**FROM:** Specifies the base image.

```dockerfile
FROM node:20-alpine
```

**WORKDIR:** Sets the working directory inside the image.

```dockerfile
WORKDIR /app
```

**COPY:** Copies files from the build context into the image.

```dockerfile
COPY package.json .
```

**ADD:** Copies files and can also handle certain archive and URL sources. `COPY` is generally preferred for ordinary file copying.

```dockerfile
ADD application.tar.gz /app/
```

**RUN:** Executes commands while building the image.

```dockerfile
RUN npm install
```

**ENV:** Defines environment variables.

```dockerfile
ENV NODE_ENV=production
```

**EXPOSE:** Documents the port on which the application listens inside the container. It does not itself publish the port to the host.

```dockerfile
EXPOSE 3000
```

**CMD:** Specifies the default command executed when the container starts. It can be overridden when running the container.

```dockerfile
CMD ["npm", "start"]
```

**ENTRYPOINT:** Defines the main executable for the container. It is commonly used when the container is intended to behave like a particular executable.

```dockerfile
ENTRYPOINT ["node"]
```

### Example Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

ENV NODE_ENV=production

EXPOSE 3000

CMD ["npm", "start"]
```

When Docker builds this file, it starts from the Node.js base image, prepares the working directory, installs dependencies, copies the application code, and defines the startup command.

### What is .dockerignore?

The `.dockerignore` file specifies files and directories that should be excluded from the Docker build context.

For example:

```text
node_modules
.git
.env
*.log
```

This prevents unnecessary files from being sent to the Docker build process.

It can reduce build-context size and avoid accidentally including sensitive or irrelevant files.

### Multi-stage builds

Multi-stage builds use multiple `FROM` instructions in a Dockerfile.

They are useful when an application needs one environment to compile or build it and a smaller environment to run the final application.

For example, a Go application can be compiled in a Go build stage, and the resulting executable can be copied into a smaller runtime image.

This reduces the size of the final image and avoids including unnecessary build tools.

---

## 6. Docker Init

`docker init` is a Docker CLI command that helps developers prepare an application for containerization.

Instead of writing every initial Docker configuration file manually, Docker Init can generate starter files based on the application type and the information provided by the developer.

### Command

```bash
docker init
```

Run this command from the application's project directory.

It may ask questions about the programming language, application entry point, port, and build or startup commands.

Based on the answers, it generates appropriate starter configuration.

Common generated files include:

- `Dockerfile` – Defines the image-building instructions.
- `.dockerignore` – Excludes unnecessary files from the build context.
- `compose.yaml` – Defines the application's Compose configuration.

### Why Docker Init is useful

Suppose a developer has a Node.js application but has not yet created Docker configuration.

The developer can run `docker init` to generate a starting Dockerfile and other relevant configuration.

The generated files must still be reviewed and customized according to the application's actual dependencies, startup commands, security requirements, and runtime configuration.

Docker Init does not automatically containerize every microservice in a project.

It also does not automatically deploy an application.

**Important:** Before using Docker Init in an existing project, check whether Dockerfiles or Compose files already exist. Do not overwrite working project configurations without reviewing them.

---

## 7. Docker Container Lifecycle

The Docker container lifecycle describes how a container is created, started, executed, stopped, restarted, and eventually removed.

A container is created from an image.

The container may move between different states depending on the commands executed and the behavior of its main process.

### Container lifecycle

```text
              Docker Image
                   |
                   v
                 CREATE
                   |
                   v
                CREATED
                   |
                   v
                 START
                   |
                   v
                RUNNING
              /    |     \
             /     |      \
            v      v       v
          PAUSE   STOP    KILL
            |      |       |
            v      v       v
          PAUSED EXITED  EXITED
            |
            v
         UNPAUSE
            |
            v
         RUNNING

         EXITED
            |
            v
         RESTART
            |
            v
         RUNNING

         EXITED
            |
            v
          REMOVE
            |
            v
          DELETED
```

### Creating a container

```bash
docker create --name my-container nginx
```

This creates a container from the Nginx image but does not start it.

### Starting a container

```bash
docker start my-container
```

This starts an existing stopped container.

### Running a container

```bash
docker run -d --name my-container -p 8080:80 nginx
```

This creates a new container and starts it.

Here, `-d` runs the container in the background, and `-p` maps the host port to the container port.

### Pausing a container

```bash
docker pause my-container
```

This temporarily freezes the processes inside the container.

### Unpausing a container

```bash
docker unpause my-container
```

This resumes the paused processes.

### Stopping a container

```bash
docker stop my-container
```

Docker sends a termination signal to the container's main process and allows it time to shut down gracefully before forcefully terminating it if necessary.

### Killing a container

```bash
docker kill my-container
```

This immediately sends a kill signal by default to the container's main process.

### Restarting a container

```bash
docker restart my-container
```

This stops and starts the existing container.

### Removing a container

```bash
docker rm my-container
```

This removes a stopped container.

### Important differences

| Command | Purpose |
|---|---|
| `docker create` | Creates without starting |
| `docker start` | Starts an existing container |
| `docker run` | Creates and starts a new container |
| `docker pause` | Suspends container processes |
| `docker unpause` | Resumes container processes |
| `docker stop` | Gracefully stops |
| `docker kill` | Immediately terminates the main process |
| `docker restart` | Restarts |
| `docker rm` | Removes a stopped container |

A container usually enters the exited state when its main process finishes or terminates. It does not automatically disappear just because it has stopped.

---

## 8. Docker Container Management

In real-world environments, containers must be continuously managed. DevOps engineers monitor their status, investigate failures, manage resources, inspect logs, and replace outdated containers.

### Creating and running containers

```bash
docker run -d --name ecommerce-app -p 8080:80 nginx
```

This starts an Nginx container in the background and makes its port 80 accessible through host port 8080.

### Listing running containers

```bash
docker ps
```

This displays containers that are currently running.

### Listing all containers

```bash
docker ps -a
```

This displays running, stopped, and exited containers.

### Executing commands inside containers

```bash
docker exec -it ecommerce-app sh
```

This opens a shell inside a running container if the image contains a compatible shell.

Engineers use this to inspect files, verify configurations, and troubleshoot problems.

### Inspecting containers

```bash
docker inspect ecommerce-app
```

This provides detailed information about a container, including its configuration, network settings, mounts, and state.

### Monitoring container resources

```bash
docker stats
```

This displays resource usage, including CPU, memory, network I/O, and block I/O.

### Restart policies

Docker provides restart policies to control what happens when a container exits.

| Policy | Behavior |
|---|---|
| `no` | Does not automatically restart |
| `always` | Always attempts to restart |
| `on-failure` | Restarts after a non-zero exit |
| `unless-stopped` | Restarts unless explicitly stopped |

Example:

```bash
docker run -d \
  --restart unless-stopped \
  --name ecommerce-app \
  nginx
```

Restart policies help keep services running, but they do not fix the underlying application problem.

### Real-world example

Suppose the product catalog service in an E-Commerce application exits unexpectedly.

A DevOps engineer would:

1. Check the container status using `docker ps -a`.
2. Check its logs using `docker logs`.
3. Inspect its configuration using `docker inspect`.
4. Check resource usage using `docker stats`.
5. Verify database connectivity and environment variables.
6. Identify and fix the actual issue.
7. Restart or replace the container as appropriate.

This is a typical container troubleshooting workflow.

---

## 9. Docker Networking

Docker networking allows containers to communicate with other containers and external systems.

For example, an E-Commerce frontend may need to communicate with backend services, while backend services may need to access databases or messaging systems.

Docker provides network drivers for different communication requirements.

### Bridge network

Bridge is the commonly used default network driver for standalone containers.

Containers attached to the same user-defined bridge network can communicate with each other.

Create a network:

```bash
docker network create ecommerce-network
```

Run a container on the network:

```bash
docker run -d \
  --name app \
  --network ecommerce-network \
  nginx
```

List networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect ecommerce-network
```

### Host network

Host networking allows a container to share the host's network namespace. It removes the normal network isolation between the container and host.

### None network

The none network driver provides a container with no normal external network connectivity, apart from limited loopback functionality.

### Overlay network

An overlay network connects containers across multiple Docker hosts. It is commonly associated with multi-host container networking.

### Port mapping

Port mapping exposes a container port through a host port.

```bash
docker run -d -p 8080:80 nginx
```

Here:

- `8080` is the host port.
- `80` is the container port.

The application can be accessed using:

```text
http://localhost:8080
```

---

## 10. Docker Volumes and Storage

Containers have a writable layer, but data stored only in that layer is tied to the container's lifecycle.

For applications such as databases, important information must remain available even if a container is removed or replaced.

Docker volumes provide persistent storage independently of a container's writable layer.

### Creating a volume

```bash
docker volume create ecommerce-data
```

### Running a container with a volume

```bash
docker run -d \
  --name database \
  -v ecommerce-data:/var/lib/postgresql/data \
  postgres
```

The named volume `ecommerce-data` is mounted at the PostgreSQL data directory.

### Listing volumes

```bash
docker volume ls
```

### Inspecting volumes

```bash
docker volume inspect ecommerce-data
```

### Removing a volume

```bash
docker volume rm ecommerce-data
```

A volume should only be removed when its data is no longer required or has been backed up.

### Bind mounts

Bind mounts connect a specific host directory or file to a location inside a container.

Example:

```bash
docker run -d \
  -v ./application:/app \
  nginx
```

Bind mounts are particularly useful during development because changes made to host files can be reflected inside the container.

### Volumes vs bind mounts

| Feature | Volume | Bind Mount |
|---|---|---|
| Storage location | Managed by Docker | Specified host path |
| Management | Docker-managed | User-managed |
| Common usage | Persistent application data | Development and file sharing |
| Portability | Generally easier to manage | Depends on host directory structure |

---

## 11. Docker Compose

Docker Compose is a tool used to define and manage multi-container applications.

An E-Commerce application contains several services that need to run together. Starting each container manually would require multiple commands and individual configuration.

Docker Compose solves this problem by defining the application services in a YAML file, commonly named `compose.yaml`.

### Why Docker Compose is used

Docker Compose allows developers to:

- Define multiple services in one file.
- Configure image names and build instructions.
- Define ports and environment variables.
- Create service networks.
- Configure persistent volumes.
- Define service dependencies.
- Start and stop multiple services together.

### Understanding compose.yaml

Consider this illustrative configuration:

```yaml
services:
  frontend:
    image: nginx:latest
    ports:
      - "8080:80"

  database:
    image: postgres:latest
    environment:
      POSTGRES_PASSWORD: example
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

**Services:** Each entry under `services` defines an application component.

**Image:** Specifies which image should be used to create the container.

**Ports:** Maps host ports to container ports.

**Environment:** Provides configuration values to the container.

**Volumes:** Connects persistent storage to a container.

The above is a simplified example for learning purposes, not the exact Compose configuration of our E-Commerce project.

### Starting services

```bash
docker compose up -d
```

This creates and starts the services defined in the Compose file.

### Building and starting services

```bash
docker compose up -d --build
```

This builds services that have build configurations and starts the application.

### Listing services

```bash
docker compose config --services
```

This displays the service names defined in the Compose configuration.

### Checking service status

```bash
docker compose ps
```

This displays the containers associated with the Compose project and their status.

### Viewing logs

```bash
docker compose logs
```

Displays logs from the services.

```bash
docker compose logs -f frontend
```

Continuously displays logs from the frontend service.

### Stopping services

```bash
docker compose stop
```

Stops the running services without removing their containers.

### Starting stopped services

```bash
docker compose start
```

Starts previously stopped containers.

### Restarting services

```bash
docker compose restart
```

Restarts the Compose services.

### Removing containers and networks

```bash
docker compose down
```

Stops and removes the Compose containers and project networks. Named volumes are not removed by default.

### Health checks and dependencies

Compose can define health checks to determine whether a service is functioning according to a specified test.

It can also define dependencies using `depends_on`.

However, basic dependency ordering does not necessarily mean an application is ready to accept requests. Health-based dependency conditions can be used when the configuration supports them.

This is important when one service depends on another, such as an application service depending on a database.

---

## 12. Docker in Our E-Commerce Project

Our E-Commerce application is based on a microservices architecture. Different services handle different responsibilities and work together to provide the complete application.

Docker is used to package and run these services as containers.

Some of the application services include:

| Service | Responsibility |
|---|---|
| Frontend | Displays the application interface |
| Product Catalog | Provides product information |
| Cart | Manages shopping cart operations |
| Checkout | Handles checkout operations |
| Payment | Handles payment-related operations |
| Shipping | Handles shipping operations |
| Currency | Provides currency conversion |
| Recommendation | Provides product recommendations |
| Email | Handles email notifications |
| Kafka | Provides messaging and event streaming |
| PostgreSQL | Stores relational data |
| Valkey Cart | Supports cart-related storage |

The application also includes observability services such as Prometheus, Grafana, Jaeger, OpenTelemetry Collector, and OpenSearch.

### How the application runs

The Docker Compose configuration defines the services required by the application.

When we execute:

```bash
docker compose up -d
```

Docker Compose reads the configuration and creates or starts the required containers.

Each service runs using its configured image or a locally built image.

Compose also manages the networks and other resources declared in the configuration.

### Checking the configured services

```bash
docker compose config --services
```

This displays the service names defined in our actual Compose configuration.

### Checking running containers

```bash
docker compose ps
```

This helps identify whether the services are running, exited, or unhealthy.

### Viewing application logs

```bash
docker compose logs -f
```

This displays logs from all configured services.

To inspect a particular service:

```bash
docker compose logs -f product-catalog
```

### Accessing the frontend

In our local setup, the frontend was accessed using:

```text
http://localhost:8080
```

The host port must be verified from the actual Compose configuration.

### Understanding service dependencies

Some services depend on other services to operate correctly.

For example, an application service may need a database or messaging service.

If a dependency is unavailable or unhealthy, the dependent service may fail to start correctly or may exit.

Therefore, when troubleshooting our E-Commerce application, we should inspect both the affected service and its dependencies.

### Understanding Docker's role in this project

Docker provides the environment in which the individual application services execute.

Docker Compose provides a centralized way to configure and manage the multiple services required by the application.

Together, they make it easier to run and troubleshoot our complete local E-Commerce application.

---

## 13. Real-World Container Management

In real-world environments, container management is a continuous process rather than a one-time activity.

Developers create application images, and DevOps engineers manage how these images are deployed, monitored, updated, and replaced.

### Building and publishing images

When developers make changes to an application, a new Docker image can be built.

```bash
docker build -t ecommerce-app:v2 .
```

The image can then be tagged and pushed to a registry.

```bash
docker tag ecommerce-app:v2 username/ecommerce-app:v2

docker push username/ecommerce-app:v2
```

The registry stores the image so that it can be used by other machines.

### Deploying a new version

When a new application version is available, the deployment process pulls the required image and replaces the old container.

For example:

```text
Old container -> ecommerce-app:v1

New image -> ecommerce-app:v2

New container -> ecommerce-app:v2
```

The old container should only be removed after the new deployment has been verified and the required rollback or recovery arrangements are considered.

### Monitoring containers

DevOps engineers continuously monitor container health and resource usage.

```bash
docker ps
```

Checks running containers.

```bash
docker stats
```

Displays resource usage.

```bash
docker logs ecommerce-app
```

Displays application logs.

```bash
docker inspect ecommerce-app
```

Displays detailed container information.

### Handling container failures

Suppose a payment service container unexpectedly exits.

A DevOps engineer should not blindly restart it without investigating the issue.

A practical process is:

1. Check whether the container is running or exited.
2. Read its logs.
3. Inspect the container configuration.
4. Check whether required environment variables are present.
5. Verify connectivity to required services.
6. Check CPU and memory usage.
7. Fix the underlying issue.
8. Restart or replace the container.
9. Verify that the service is functioning properly.

### Container resource management

Containers share host resources, so one service should not consume all available CPU or memory.

Docker allows resource limits to be configured.

For example:

```bash
docker run -d \
  --name ecommerce-app \
  --memory="512m" \
  --cpus="1.0" \
  nginx
```

This sets a memory limit of 512 MB and a CPU limit of one CPU.

Actual resource limits should be selected according to application requirements and available host resources.

### Container cleanup

Over time, unused images, stopped containers, and unused networks can consume disk space.

Useful commands include:

```bash
docker system df
docker container prune
docker image prune
docker network prune
```

These commands help identify and remove unused resources.

Cleanup commands should be used carefully, especially on shared machines.

### Container security

Containers must be managed securely.

Important practices include:

- Avoid running containers as root when unnecessary.
- Use trusted base images.
- Keep images updated.
- Scan images for known vulnerabilities.
- Avoid hardcoding passwords and secret keys.
- Use environment-specific configuration.
- Restrict container permissions.
- Apply appropriate CPU and memory limits.
- Expose only required ports.

---

## 14. Docker Troubleshooting

Troubleshooting is an important responsibility of a DevOps engineer.

A container may fail because of an application error, incorrect configuration, missing dependencies, network problems, or insufficient resources.

### Container exits unexpectedly

Check all containers:

```bash
docker ps -a
```

Check the container logs:

```bash
docker logs container-name
```

The logs may reveal application errors, missing environment variables, or connection failures.

### Port already in use

If a host port is already occupied, Docker may fail to start a container with the requested port mapping.

Check the host port and use a different available port if appropriate.

### Image not found

Check whether the image name and tag are correct.

```bash
docker images
```

If necessary, pull the required image:

```bash
docker pull nginx:latest
```

### Container is unhealthy

A container may be running but marked unhealthy because its configured health check is failing.

Inspect the container:

```bash
docker inspect container-name
```

Check its logs and investigate why the health-check command is failing.

### Networking issues

Check available networks:

```bash
docker network ls
```

Inspect the relevant network:

```bash
docker network inspect network-name
```

Verify that the required containers are connected to the correct network and that their service names and ports are configured correctly.

### Resource issues

Check resource usage:

```bash
docker stats
```

A container may become slow or fail because of insufficient memory or CPU resources.

### Practical troubleshooting workflow

```text
Application Not Working
          |
          v
  Check Container Status
          |
          v
    Check Application Logs
          |
          v
   Inspect Configuration
          |
          v
    Check Dependencies
          |
          v
 Check Network and Resources
          |
          v
     Identify Root Cause
          |
          v
      Fix the Problem
          |
          v
     Verify Application
```

---

## 15. Important Docker and Docker Compose Commands

| Command | Purpose |
|---|---|
| `docker --version` | Displays Docker version |
| `docker info` | Displays Docker system information |
| `docker init` | Generates starter Docker configuration |
| `docker pull` | Downloads an image |
| `docker build` | Builds an image |
| `docker images` | Lists local images |
| `docker tag` | Creates an image tag |
| `docker push` | Pushes an image to a registry |
| `docker run` | Creates and starts a container |
| `docker create` | Creates a container |
| `docker start` | Starts a container |
| `docker stop` | Stops a container |
| `docker restart` | Restarts a container |
| `docker kill` | Immediately terminates the main process |
| `docker pause` | Pauses container processes |
| `docker unpause` | Resumes container processes |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker logs` | Displays container logs |
| `docker exec` | Executes commands inside a running container |
| `docker inspect` | Displays detailed object information |
| `docker stats` | Displays resource usage |
| `docker rm` | Removes a container |
| `docker rmi` | Removes an image |
| `docker network ls` | Lists Docker networks |
| `docker volume ls` | Lists Docker volumes |
| `docker compose up -d` | Starts Compose services |
| `docker compose down` | Stops and removes Compose containers and networks |
| `docker compose ps` | Displays Compose service status |
| `docker compose logs` | Displays Compose service logs |
| `docker compose restart` | Restarts Compose services |

---

## 16. Key Learnings

After completing this topic, I should be able to:

- Explain Docker and containerization.
- Understand the difference between containers and virtual machines.
- Explain Docker's client-server architecture.
- Understand Docker images and image layers.
- Write and understand Dockerfiles.
- Explain the purpose of Docker Init.
- Understand the complete Docker container lifecycle.
- Create, start, stop, restart, inspect, and remove containers.
- Understand Docker networking and persistent storage.
- Use Docker Compose to manage multi-container applications.
- Explain how Docker and Compose are used in our E-Commerce project.
- Monitor containers and troubleshoot common failures.
- Understand real-world container management and security practices.

---

## 17. Interview Questions and Answers

### 1. What is Docker?

Docker is an open-source containerization platform used to package applications and their dependencies into containers so they can run consistently across environments.

### 2. What is containerization?

Containerization is the process of packaging an application and its dependencies into an isolated execution environment called a container.

### 3. What is the difference between a Docker image and a container?

An image is a read-only template used to create containers. A container is an instance of an image that can execute an application.

### 4. What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a Docker image.

### 5. What is Docker Compose?

Docker Compose is a tool used to define and manage multi-container applications using a YAML configuration file.

### 6. What is Docker Init?

Docker Init is a command that generates starter Docker configuration files for an application, helping developers begin containerization.

### 7. Explain the Docker container lifecycle.

A container is created from an image, started, and enters the running state. It can be paused, resumed, stopped, restarted, and eventually removed.

### 8. What is the difference between `docker run` and `docker start`?

`docker run` creates and starts a new container, whereas `docker start` starts an existing stopped container.

### 9. What is the difference between `CMD` and `ENTRYPOINT`?

`CMD` provides a default command or arguments that can be overridden. `ENTRYPOINT` defines the main executable that the container runs.

### 10. What is the purpose of `.dockerignore`?

It excludes unnecessary files and directories from the Docker build context, helping reduce build size and avoid including irrelevant or sensitive files.

### 11. What are Docker image layers?

Image layers are filesystem changes that form a Docker image. They support caching and help make image builds more efficient.

### 12. What is a Docker volume?

A Docker volume is a Docker-managed storage mechanism used to persist data independently of a container's writable layer.

### 13. What is Docker networking?

Docker networking allows containers to communicate with each other and external systems.

### 14. What is the difference between `docker stop` and `docker kill`?

`docker stop` attempts graceful termination, whereas `docker kill` immediately sends a kill signal by default.

### 15. How do you check container logs?

```bash
docker logs container-name
```

### 16. How do you enter a running container?

```bash
docker exec -it container-name sh
```

### 17. How do you monitor Docker container resource usage?

```bash
docker stats
```

### 18. How is Docker used in our E-Commerce project?

Docker packages the application's microservices into images and runs them as containers. Docker Compose defines and manages the multiple services required to run the application.

### 19. Why is Docker Compose useful in a microservices application?

It allows multiple services to be configured and managed centrally instead of manually running and configuring each container.

### 20. How do you troubleshoot an exited container?

First, I check its status using `docker ps -a`, then inspect its logs using `docker logs`. I investigate application configuration, dependencies, networking, and resource usage before restarting or replacing the container.

### 21. What happens to data when a container is removed?

Data stored only in the container's writable layer is removed with the container. Data stored in separately managed volumes can remain.

### 22. How are containers managed in real-world environments?

Containers are created from versioned images, monitored through logs and resource metrics, restarted or replaced when necessary, and updated through controlled deployment processes. Persistent application data is stored separately.

---

## References

- Docker Documentation: https://docs.docker.com/
- Docker Get Started: https://docs.docker.com/get-started/
- Dockerfile Reference: https://docs.docker.com/reference/dockerfile/
- Docker Compose Documentation: https://docs.docker.com/compose/
- Docker CLI Reference: https://docs.docker.com/reference/cli/docker/
- Docker Init: https://docs.docker.com/reference/cli/docker/init/