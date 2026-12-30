# Docker Fundamentals

## 1. Introduction to Docker

Docker is an open-source containerization platform used to develop, package, ship, and run applications inside lightweight, isolated environments called containers.

It allows developers to package an application along with its dependencies, libraries, configuration files, and runtime environment.

This ensures that an application behaves consistently across different environments such as development, testing, and production.

### Why Docker?

Before Docker, applications often worked on a developer's machine but failed in another environment because of differences in:

- Operating systems
- Programming language versions
- Installed dependencies
- Runtime configurations
- System libraries

Docker solves these problems by packaging the application and its dependencies into a container.

### Benefits of Docker

- **Portability:** Run applications consistently across different environments.
- **Isolation:** Each container runs independently.
- **Lightweight:** Containers share the host operating system kernel.
- **Scalability:** Multiple containers can be created when application demand increases.
- **Faster Deployment:** Applications can be deployed using pre-built images.
- **Consistency:** Reduces environment-related issues.

---

## 2. Why Docker is Needed in DevOps

DevOps focuses on automating and improving the software development lifecycle.

Docker plays an important role by providing a consistent environment throughout the development and deployment process.

### Without Docker

1. Developers install dependencies manually.
2. Applications may work differently on different machines.
3. Environment configuration becomes difficult.
4. Deployment involves repetitive setup.
5. Troubleshooting environment-related problems takes time.

### With Docker

1. Developers create a Dockerfile.
2. Docker builds an image using the Dockerfile.
3. The image is used to create containers.
4. The same image can be used in development, testing, and production.
5. Deployment becomes more consistent and repeatable.

### Role of Docker in DevOps

Docker integrates with CI/CD pipelines to automate application building, testing, packaging, and deployment.

---

## 3. Docker Architecture

Docker follows a client-server architecture.

Its main components are:

1. Docker Client
2. Docker Daemon
3. Docker Host
4. Docker Registry
5. Docker Objects

### 3.1 Docker Client

The Docker Client is the interface through which users interact with Docker.

Users execute commands such as:

```bash
docker build
docker pull
docker run
docker ps
docker stop
```

The Docker Client communicates with the Docker Daemon through a REST API.

### 3.2 Docker Daemon

The Docker Daemon (`dockerd`) is responsible for managing Docker objects.

Its responsibilities include:

- Building images
- Running containers
- Managing networks
- Managing volumes
- Communicating with registries

### 3.3 Docker Host

The Docker Host is the system where Docker runs.

It contains the Docker Daemon, images, containers, networks, and volumes.

### 3.4 Docker Registry

A Docker Registry stores and distributes Docker images.

Examples:

- Docker Hub
- Amazon Elastic Container Registry (Amazon ECR)
- GitHub Container Registry (GHCR)

Docker Hub is a commonly used public registry.

### 3.5 Docker Objects

Docker works with several objects:

- Images
- Containers
- Networks
- Volumes

---

## 4. Docker Engine and Docker CLI

### Docker Engine

Docker Engine is the containerization technology responsible for building and running containers.

It includes:

- Docker Daemon (`dockerd`)
- Docker API
- Docker CLI

### Docker CLI

Docker CLI stands for Command Line Interface.

It allows users to communicate with Docker Engine using terminal commands.

Examples:

```bash
docker version
docker info
docker ps
docker images
```

### Docker CLI vs Docker Daemon

| Docker CLI | Docker Daemon |
|---|---|
| Accepts user commands | Processes Docker requests |
| Provides command-line interface | Manages Docker objects |
| Communicates with the daemon | Builds and runs containers |
| Example: `docker run` | Example: `dockerd` |

---

## 5. Docker Images and Containers

### 5.1 Docker Image

A Docker Image is a read-only template used to create containers.

It contains:

- Application code
- Runtime environment
- Dependencies
- Libraries
- Configuration instructions

An image is built using a Dockerfile or obtained from a registry.

Examples:

```bash
docker pull nginx
docker pull ubuntu
docker pull redis
```

### 5.2 Docker Container

A Docker Container is a running or stopped instance of a Docker Image.

It provides an isolated environment in which an application can execute.

Examples:

```bash
docker run nginx
docker ps
docker stop <container_id>
```

### Difference Between Image and Container

| Docker Image | Docker Container |
|---|---|
| Read-only template | Instance of an image |
| Used to create containers | Runs the application |
| Does not execute by itself | Executes the application process |
| Can create multiple containers | Created from an image |

**Example:**

An Nginx image is like a template. When we run that image, Docker creates an Nginx container.

---

## 6. Dockerfile Fundamentals

A Dockerfile is a text file containing instructions used to build a Docker image.

It defines the application environment and the steps required to package the application.

### Important Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Specifies the base image |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files into the image |
| `ADD` | Copies files and supports additional operations |
| `RUN` | Executes commands during image building |
| `ENV` | Defines environment variables |
| `EXPOSE` | Documents the port used by the application |
| `CMD` | Specifies the default command when a container starts |
| `ENTRYPOINT` | Defines the main executable |
| `USER` | Sets the user for subsequent instructions |
| `ARG` | Defines build-time variables |

### Example Dockerfile

```dockerfile
FROM nginx:alpine

WORKDIR /usr/share/nginx/html

COPY index.html .

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Explanation

1. `FROM nginx:alpine` – Uses a lightweight Nginx base image.
2. `WORKDIR` – Sets the working directory.
3. `COPY` – Copies the application HTML file.
4. `EXPOSE` – Documents port 80.
5. `CMD` – Starts the Nginx server in the foreground.

### Building an Image

```bash
docker build -t my-nginx-app:v1 .
```

### Running a Container

```bash
docker run -d -p 8080:80 --name nginx-container my-nginx-app:v1
```

The application can now be accessed at:

```text
http://localhost:8080
```

---

## 7. Docker Hub and Image Registries

A Docker Registry is a storage and distribution system for Docker images.

Docker Hub is a popular cloud-based registry where developers can find, store, and share images.

### Important Commands

Pull an image:

```bash
docker pull nginx
```

List downloaded images:

```bash
docker images
```

Tag an image:

```bash
docker tag my-nginx-app:v1 username/my-nginx-app:v1
```

Log in to Docker Hub:

```bash
docker login
```

Push an image:

```bash
docker push username/my-nginx-app:v1
```

Remove an image:

```bash
docker rmi nginx
```

---

## 8. Essential Docker Commands

### Image Management

```bash
docker images
docker pull nginx
docker build -t myapp:v1 .
docker rmi <image_id>
docker image inspect <image_name>
```

### Container Management

```bash
docker run nginx
docker run -d nginx
docker ps
docker ps -a
docker stop <container_id>
docker start <container_id>
docker restart <container_id>
docker rm <container_id>
```

### Container Interaction

```bash
docker exec -it <container_id> sh
docker logs <container_id>
docker inspect <container_id>
docker stats
```

### System Management

```bash
docker version
docker info
docker system df
docker system prune
```

**Note:** `docker system prune` removes unused Docker resources. Review what will be deleted before confirming.

---

## 9. Docker Networking and Volumes – Introduction

### Docker Networking

Docker Networking allows containers to communicate with one another and with external systems.

Common network drivers:

- **Bridge:** Default network driver for standalone containers.
- **Host:** Shares the host network namespace.
- **None:** Disables container networking.
- **Overlay:** Enables communication across multiple Docker hosts.

Example:

```bash
docker network ls
docker network create my-network
docker network inspect my-network
```

### Docker Volumes

Docker Volumes provide persistent storage for container data.

Container data stored only in the container's writable layer may be lost when the container is removed.

Volumes help preserve data independently of a container's lifecycle.

Example:

```bash
docker volume create my-volume
docker volume ls
docker volume inspect my-volume
```

---

## 10. Docker in Real-World DevOps

Docker is commonly used in the following stages:

1. **Development:** Developers package applications with dependencies.
2. **Build:** Docker builds an image from the Dockerfile.
3. **Testing:** Containers provide consistent test environments.
4. **Registry:** Images are pushed to a container registry.
5. **Deployment:** Images are deployed on servers or Kubernetes clusters.
6. **Monitoring:** Container health, logs, and resource usage are monitored.

### Docker in the E-Commerce DevOps Project

Our E-Commerce project uses multiple microservices.

Each microservice can run inside its own container with its required dependencies.

Docker helps us:

- Package individual microservices.
- Run multiple services independently.
- Maintain consistent environments.
- Simplify local development.
- Prepare applications for deployment using Kubernetes.

Docker Compose will be covered in Part 2.

---

## 11. Important Interview Questions

1. What is Docker?
2. Why is Docker used in DevOps?
3. What is containerization?
4. What is the difference between a virtual machine and a container?
5. Explain Docker architecture.
6. What is Docker Engine?
7. What is the difference between Docker CLI and Docker Daemon?
8. What is a Docker image?
9. What is a Docker container?
10. What is a Dockerfile?
11. Explain the difference between `CMD` and `ENTRYPOINT`.
12. What is Docker Hub?
13. What is the difference between `COPY` and `ADD`?
14. What are Docker volumes?
15. What is Docker networking?
16. What happens when we execute `docker run`?
17. What is the difference between `docker run` and `docker start`?
18. How does Docker help in CI/CD?

---

## 12. Conclusion

Docker is an important technology in modern DevOps practices.

It provides a standardized way to package and run applications using containers.

Understanding Docker images, containers, Dockerfiles, networking, volumes, and essential commands creates a strong foundation for working with microservices and container orchestration platforms such as Kubernetes.

In the next part, we will explore Docker Compose and understand how Docker is used practically in our E-Commerce microservices project.

---

## References

- Docker Documentation: https://docs.docker.com/
- Docker Get Started: https://docs.docker.com/get-started/
- Docker Hub: https://hub.docker.com/
- Dockerfile Reference: https://docs.docker.com/reference/dockerfile/
- Docker CLI Reference: https://docs.docker.com/reference/cli/docker/