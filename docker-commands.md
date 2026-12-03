# Docker Command Cheat Sheet

## 1. Image Commands
```bash
# List all local Docker images
docker images

# Pull an image from Docker Hub
docker pull nginx:latest

# Build an image from a Dockerfile in the current directory
docker build -t my-app:v1 .

# Build without using cache
docker build --no-cache -t my-app:v1 .

# Tag an existing image for Docker Hub
docker tag my-app:v1 hymavathigonti/my-app:v1

# Push an image to Docker Hub (run 'docker login' first)
docker push hymavathigonti/my-app:v1

# Remove a specific image
docker rmi <image-id-or-name>

# Remove all unused/dangling images
docker image prune -a
```

---

## 2. Container Lifecycle & Management
```bash
# List currently running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# Run a container in the background (-d), map ports (-p host:container), and name it
docker run -d --name my-nginx -p 8080:80 nginx

# Run an interactive container with a terminal session
docker run -it --name ubuntu-test ubuntu /bin/bash

# Start, stop, or restart an existing container
docker start <container-name>
docker stop <container-name>
docker restart <container-name>

# Remove a stopped container (add -f to force remove a running container)
docker rm <container-name>
docker rm -f <container-name>

# Remove all stopped containers
docker container prune
```

---

## 3. Debugging & Inspection
```bash
# View container logs (add -f to follow/stream live logs)
docker logs <container-name>
docker logs -f <container-name>

# Open an interactive shell inside a running container
docker exec -it <container-name> /bin/bash
docker exec -it <container-name> sh

# View low-level configuration, IP address, and mounts of a container
docker inspect <container-name>

# Monitor live CPU, memory, and network usage of containers
docker stats

# Copy files between EC2 host and a container
docker cp <local-file> <container-name>:/path/in/container
docker cp <container-name>:/path/in/container <local-destination>
```

---

## 4. Docker Networks
```bash
# List all Docker networks
docker network ls

# Create a custom bridge network
docker network create my-custom-net

# Run a container attached to a specific network
docker run -d --name db --network my-custom-net mysql:8.0

# Connect or disconnect an existing container to/from a network
docker network connect my-custom-net <container-name>
docker network disconnect my-custom-net <container-name>

# Inspect network details and connected containers
docker network inspect my-custom-net

# Remove unused networks
docker network prune
```

---

## 5. Docker Volumes (Persistent Storage)
```bash
# List all Docker volumes
docker volume ls

# Create a named volume
docker volume create my-data-vol

# Run a container with a named volume mounted
docker run -d --name mysql-db -v my-data-vol:/var/lib/mysql mysql:8.0

# Run a container with a host bind mount (e.g., mounting index.html)
docker run -d --name web -p 8081:80 -v \$(pwd)/index.html:/usr/share/nginx/html/index.html nginx

# Inspect volume mount path on host
docker volume inspect my-data-vol

# Remove unused volumes
docker volume prune
```

---

## 6. Docker Compose (Multi-Container Apps)
```bash
# Start all services defined in docker-compose.yml in detached mode
docker compose up -d

# Rebuild images and start services
docker compose up -d --build

# Check status of compose services
docker compose ps

# View logs for all services (or a specific service)
docker compose logs -f
docker compose logs -f <service-name>

# Stop and remove containers and networks created by compose
docker compose down

# Stop and remove containers, networks, AND volumes
docker compose down -v
```

---

## 7. Full System Cleanup
```bash
# Remove all stopped containers, unused networks, dangling images, and build cache
docker system prune -a
```
