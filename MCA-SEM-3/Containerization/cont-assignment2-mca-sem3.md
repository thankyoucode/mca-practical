# Containerization — Assignment 2
## Q1. Explain the architecture and key components of Docker.

### Definition (Wikipedia reference)

> **Docker** — *"Docker is a set of platform as a service (PaaS) products that use OS-level virtualization to deliver software in packages called containers."* (Wikipedia)

Docker follows a **client–server architecture**. The Docker **client** sends commands to the Docker **daemon**, which builds, runs and manages containers using images pulled from a **registry**.

### Architecture Diagram

<div style="font-family:Arial,sans-serif;margin:18px 0;font-size:13px;text-align:center;">
  <div style="display:flex;gap:18px;justify-content:center;align-items:stretch;flex-wrap:wrap;">
    <div style="border:2px solid #2980b9;border-radius:9px;padding:12px;width:160px;background:#eaf2f8;">
      <div style="font-weight:bold;color:#2980b9;">Docker Client</div>
      <div style="font-size:12px;margin-top:6px;">docker build<br>docker pull<br>docker run</div>
      <div style="font-size:11px;color:#555;margin-top:6px;">CLI / API</div>
    </div>
    <div style="align-self:center;font-size:22px;color:#555;">&#8644;</div>
    <div style="border:2px solid #27ae60;border-radius:9px;padding:12px;width:180px;background:#e9f7ef;">
      <div style="font-weight:bold;color:#27ae60;">Docker Daemon (dockerd)</div>
      <div style="font-size:12px;margin-top:6px;">builds images<br>runs containers<br>manages networks/volumes</div>
      <div style="font-size:11px;color:#555;margin-top:6px;">containerd + runc</div>
    </div>
    <div style="align-self:center;font-size:22px;color:#555;">&#8644;</div>
    <div style="border:2px solid #8e44ad;border-radius:9px;padding:12px;width:160px;background:#f4ecf7;">
      <div style="font-weight:bold;color:#8e44ad;">Registry</div>
      <div style="font-size:12px;margin-top:6px;">Docker Hub<br>private registry</div>
      <div style="font-size:11px;color:#555;margin-top:6px;">stores images</div>
    </div>
  </div>
  <div style="margin:14px auto 0;max-width:560px;border:2px solid #34495e;border-radius:9px;padding:10px;background:#f8f9f9;">
    <div style="font-weight:bold;color:#34495e;">Objects managed by the daemon</div>
    <div style="display:flex;gap:10px;justify-content:center;margin-top:8px;flex-wrap:wrap;">
      <span style="padding:5px 10px;background:#d6eaf8;border-radius:6px;">Images</span>
      <span style="padding:5px 10px;background:#d5f5e3;border-radius:6px;">Containers</span>
      <span style="padding:5px 10px;background:#fdebd0;border-radius:6px;">Volumes</span>
      <span style="padding:5px 10px;background:#fadbd8;border-radius:6px;">Networks</span>
    </div>
  </div>
</div>

### Key Components

1. **Docker Client (`docker`):** the command-line interface / REST API that the user interacts with. It sends commands to the daemon.
2. **Docker Daemon (`dockerd`):** the background service that builds, runs and manages containers. It listens for API requests.
3. **Docker Registry:** stores and distributes images (public: Docker Hub; private: Harbor, AWS ECR, Azure ACR).
4. **Docker Images:** read-only templates with instructions for creating containers.
5. **Docker Containers:** runnable instances of images.
6. **Docker Objects:**
   - **Volumes** — persistent storage.
   - **Networks** — communication between containers.
7. **Container Runtime:** `containerd` (high-level) and `runc` (low-level, creates namespaces and cgroups).
8. **Dockerfile:** a text recipe for building an image.
9. **Docker Compose:** a tool to define and run multi-container apps.

### How a command flows

`docker run nginx` → client sends API request → daemon checks locally for the `nginx` image → if absent, pulls it from the registry → creates a container with a writable layer → runs the process with namespaces/cgroups → returns the container ID to the client.

**Conclusion:** Docker's client–server architecture separates the user interface (client) from image/container management (daemon) and image storage (registry), enabling portable, reproducible deployments.

---

## Q2. What are Docker images and containers? Write commands to create, run, and manage Docker containers.

### Definition (Wikipedia reference)

> **Docker image** — *"A Docker image is a read-only template with instructions for creating a Docker container."* (Wikipedia)

> **Docker container** — *"A Docker container is a runnable instance of an image."* (Wikipedia)

### Docker Image vs Container

| Point | Image | Container |
|---|---|---|
| Nature | Read-only template | Running instance with writable layer |
| Mutable? | No (immutable) | Yes (changes in writable layer) |
| Created by | `docker build` / `docker pull` | `docker run` / `docker create` |
| Stored as | Layers | Image layers + writable container layer |
| Example | `nginx:latest` | A running nginx web server |

An image is like a **class**; a container is like an **object** (instance). Multiple containers can be created from one image.

### Commands to Create, Run and Manage Containers

```bash
# Pull an image from a registry
docker pull nginx:latest

# List local images
docker images

# Create a container without starting it
docker create --name web -p 8080:80 nginx

# Create and run a container (foreground)
docker run -p 8080:80 nginx

# Run detached (background)
docker run -d --name web -p 8080:80 nginx

# Run interactive shell
docker run -it ubuntu /bin/bash

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Start / stop / restart
docker start web
docker stop web
docker restart web

# Execute a command in a running container
docker exec -it web /bin/bash

# View logs
docker logs -f web

# Inspect details
docker inspect web

# Show resource usage
docker stats

# Copy files
docker cp web:/usr/share/nginx/html/index.html ./index.html

# Remove a container
docker rm web

# Force remove a running container
docker rm -f web
```

### Practical Example

```bash
docker run -d --name mynginx -p 8080:80 nginx
# Browser: http://localhost:8080  -> Nginx welcome page
docker exec -it mynginx /bin/bash
docker stop mynginx
docker rm mynginx
```

**Conclusion:** An image is an immutable template; a container is its running instance. The commands above cover pulling, creating, running, inspecting, and removing containers.

---

## Q3. Explain Docker volumes and networks, and demonstrate their usage with examples.

### Definition (Wikipedia reference)

> **Docker volume** — *"A Docker volume is a persistent storage mechanism managed by Docker, used to persist data generated by and used by Docker containers."* (Wikipedia)

> **Docker network** — *"Docker networking allows containers to communicate with each other and with the outside world through virtual networks managed by the Docker daemon."* (Wikipedia)

### Docker Volumes

Containers have an **ephemeral writable layer** — data is lost when the container is removed. **Volumes** provide storage that lives outside the container lifecycle.

**Types of mounts:**

| Type | Managed by | Use case |
|---|---|---|
| **Named volume** | Docker | Database data, persistent app data |
| **Bind mount** | Host path | Development, config files |
| **tmpfs mount** | Memory | Temporary sensitive data |

**Volume commands:**

```bash
docker volume create mydata            # create a volume
docker volume ls                       # list volumes
docker volume inspect mydata           # details
docker run -d --name db -v mydata:/var/lib/mysql mysql:8   # named volume
docker run -d -v /host/path:/container/path nginx          # bind mount
docker volume rm mydata                # remove a volume
docker volume prune                    # remove unused volumes
```

**Example:** Run MySQL with persistent storage:

```bash
docker volume create mysql_data
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=root \
  -v mysql_data:/var/lib/mysql mysql:8
```

The database data survives even if the `mysql` container is removed and recreated.

### Docker Networks

Docker networks let containers communicate. Default drivers:

| Driver | Purpose |
|---|---|
| **bridge** | Default; containers on the same bridge can talk |
| **host** | Container shares host network |
| **none** | No networking |
| **overlay** | Multi-host (Swarm) networking |
| **macvlan** | Assign MAC addresses, appear as physical devices |

**Network commands:**

```bash
docker network create mynet            # create a bridge network
docker network ls                      # list networks
docker network inspect mynet           # details
docker run -d --name app1 --network mynet nginx
docker run -d --name app2 --network mynet alpine sleep 3600
docker network connect mynet app1      # connect a container
docker network disconnect mynet app1   # disconnect
docker network rm mynet                # remove
docker network prune                   # remove unused
```

**Example:** Two containers on a custom network can resolve each other by name:

```bash
docker network create appnet
docker run -d --name web --network appnet nginx
docker run -it --network appnet alpine ping web
```

`ping web` works because Docker provides **embedded DNS** on user-defined bridge networks.

**Conclusion:** Volumes persist data beyond a container's life, and Docker networks provide controlled, name-based communication between containers and the host.

---

## Q4. Explain Container Network Model (CNM).

### Definition (Wikipedia reference)

> **Container Network Model (CNM)** — *"The Container Network Model is Docker's specification for container networking. It defines how containers are connected to networks and how they communicate."* (Wikipedia)

Docker's networking is based on the **Container Network Model (CNM)**, implemented by **libnetwork**. CNM provides an abstraction to build and manage networks in a **driver-agnostic** way.

### CNM Components

1. **Sandbox** — an isolated network stack for a container (its own interfaces, routing table, DNS, firewall). Implemented using Linux **network namespaces**.
2. **Endpoint** — a network interface that connects a sandbox to a network. One endpoint = one veth pair.
3. **Network** — a group of endpoints that can communicate. Implemented by a **driver** (bridge, overlay, host, etc.).

### CNM Diagram

<div style="font-family:Arial,sans-serif;text-align:center;margin:18px 0;font-size:13px;">
  <div style="border:2px solid #8e44ad;border-radius:10px;padding:12px;max-width:560px;margin:0 auto;background:#f8f5fb;">
    <div style="font-weight:bold;color:#8e44ad;margin-bottom:10px;">Docker Network (Driver: bridge / overlay)</div>
    <div style="display:flex;gap:30px;justify-content:center;flex-wrap:wrap;">
      <div style="border:2px solid #2980b9;border-radius:8px;padding:9px;background:#eaf2f8;width:180px;">
        <div style="font-weight:bold;color:#2980b9;">Container A</div>
        <div style="font-size:12px;margin-top:5px;">Sandbox (netns)</div>
        <div style="font-size:12px;">Endpoint (eth0) &#8595;</div>
      </div>
      <div style="border:2px solid #27ae60;border-radius:8px;padding:9px;background:#e9f7ef;width:180px;">
        <div style="font-weight:bold;color:#27ae60;">Container B</div>
        <div style="font-size:12px;margin-top:5px;">Sandbox (netns)</div>
        <div style="font-size:12px;">Endpoint (eth0) &#8595;</div>
      </div>
    </div>
    <div style="margin-top:10px;padding:7px;background:#d5dbdb;border-radius:6px;font-weight:bold;">Virtual Bridge / Overlay network</div>
    <div style="margin-top:6px;padding:7px;background:#95a5a6;color:#fff;border-radius:6px;font-weight:bold;">Host Network Interface</div>
  </div>
</div>

### How CNM works

1. The **daemon** creates a **network** using a driver.
2. When a container starts, libnetwork creates a **sandbox** and attaches an **endpoint** to the chosen network.
3. Endpoints are connected through a **virtual switch** (e.g., Linux bridge for the bridge driver).
4. On user-defined networks, Docker runs an **embedded DNS server** so containers resolve each other by name.
5. The driver decides the actual data-plane (veth pairs, VXLAN tunnels, host interfaces).

### Drivers under CNM

| Driver | Data plane | Use |
|---|---|---|
| `bridge` | Linux bridge + veth | Single-host default |
| `overlay` | VXLAN | Multi-host Swarm |
| `host` | Host interfaces | Max performance |
| `macvlan` | Assigns MAC | Legacy apps |
| `none` | No network | Isolated containers |

**Conclusion:** CNM standardises container networking through the **sandbox–endpoint–network** model, letting Docker plug in different drivers without changing how containers are connected.

---

## Q5. Explain image with layers.

### Definition (Wikipedia reference)

> **Docker image layers** — *"A Docker image is built up from a series of layers. Each layer represents an instruction in the image's Dockerfile. Each layer except the very last one is read-only."* (Wikipedia)

### Concept

- Each Dockerfile instruction (`RUN`, `COPY`, `ADD`, etc.) creates a **new layer**.
- Layers are **read-only** and **content-addressed** (identified by a hash).
- Layers are **shared and cached**: if two images use the same base layer, it is stored only once.
- The final container adds a thin **writable layer** on top of all image layers (copy-on-write).

### Diagram — Image Layers

<div style="font-family:Arial,sans-serif;margin:18px auto;max-width:400px;font-size:13px;">
  <div style="border:2px solid #e74c3c;border-radius:7px;padding:9px;background:#fadbd8;text-align:center;font-weight:bold;">Container writable layer (copy-on-write)</div>
  <div style="text-align:center;color:#555;">&#8593; created at run time</div>
  <div style="border:2px solid #e67e22;border-radius:7px;padding:9px;background:#fdebd0;text-align:center;">Layer 4 — COPY app.py /app/</div>
  <div style="border:2px solid #f1c40f;border-radius:7px;padding:9px;background:#fcf3cf;text-align:center;">Layer 3 — RUN pip install -r requirements.txt</div>
  <div style="border:2px solid #27ae60;border-radius:7px;padding:9px;background:#d5f5e3;text-align:center;">Layer 2 — RUN apt-get install python3</div>
  <div style="border:2px solid #2980b9;border-radius:7px;padding:9px;background:#d6eaf8;text-align:center;">Layer 1 — Base image: python:3.11-slim</div>
  <div style="text-align:center;color:#555;margin-top:6px;">Read-only image layers (shared &amp; cached)</div>
</div>

### Example Dockerfile and Layers

```dockerfile
FROM python:3.11-slim              # Layer 1 (base)
RUN apt-get update && apt-get install -y curl   # Layer 2
COPY requirements.txt /app/        # Layer 3
RUN pip install -r requirements.txt # Layer 4
COPY . /app/                       # Layer 5
CMD ["python", "app.py"]           # metadata
```

### Layer Caching

If `requirements.txt` does not change, Docker reuses the cached `pip install` layer, making rebuilds fast. **Order matters:** put rarely-changing instructions (dependency install) before frequently-changing ones (source copy).

### Benefits of Layering

- **Storage efficiency:** shared layers are stored once.
- **Fast builds:** caching avoids redoing unchanged steps.
- **Fast distribution:** only changed layers are pushed/pulled.
- **Immutability:** read-only layers guarantee reproducibility.

**Conclusion:** A Docker image is a stack of read-only, cached layers created from Dockerfile instructions, topped with a writable container layer — enabling efficient storage, fast builds and sharing.

---

## Q6. Explain every command of image in detail.

### Definition (Wikipedia reference)

Docker **image commands** are CLI commands used to build, list, inspect, tag, save, load, push, pull and remove images.

### Image Commands

| Command | Description | Example |
|---|---|---|
| `docker build` | Build an image from a Dockerfile | `docker build -t myapp:1.0 .` |
| `docker images` | List local images | `docker images` |
| `docker pull` | Download an image from a registry | `docker pull nginx:latest` |
| `docker push` | Upload an image to a registry | `docker push user/myapp:1.0` |
| `docker tag` | Create an alias/tag for an image | `docker tag myapp:1.0 user/myapp:1.0` |
| `docker rmi` | Remove one or more images | `docker rmi nginx:latest` |
| `docker inspect` | Show detailed image JSON | `docker inspect nginx` |
| `docker history` | Show layer history of an image | `docker history nginx` |
| `docker save` | Save an image to a tar archive | `docker save -o app.tar myapp:1.0` |
| `docker load` | Load an image from a tar archive | `docker load -i app.tar` |
| `docker import` | Create an image from a tarball/filesystem | `docker import rootfs.tar myimage:1.0` |
| `docker export` | Export a container's filesystem | `docker export mycontainer -o fs.tar` |
| `docker commit` | Create an image from a container's changes | `docker commit mycontainer myimage:1.0` |
| `docker image prune` | Remove unused images | `docker image prune -a` |
| `docker search` | Search Docker Hub | `docker search mysql` |

### Detailed Explanations

- **`docker build`** — reads a `Dockerfile` and builds layers. Flags: `-t` (tag), `-f` (Dockerfile path), `--no-cache`, `--build-arg`.
- **`docker pull`** — fetches an image and its layers from a registry; `:latest` is the default tag.
- **`docker push`** — uploads local image layers to a registry (must be tagged with the registry path).
- **`docker tag`** — does not copy the image; it creates another reference (name:tag) to the same image ID.
- **`docker rmi`** — deletes an image; fails if a container uses it (use `-f` to force).
- **`docker history`** — shows each layer, its size and the command that created it (useful for auditing).
- **`docker save` / `docker load`** — move images between machines without a registry.
- **`docker commit`** — snapshots a container's changes into a new image (not recommended for production; use Dockerfile).
- **`docker image prune`** — reclaims disk space by removing dangling/unused images.

### Example Workflow

```bash
docker build -t myapp:1.0 .
docker tag myapp:1.0 kishan/myapp:1.0
docker push kishan/myapp:1.0
docker history myapp:1.0
docker save -o myapp.tar myapp:1.0
docker load -i myapp.tar
docker rmi kishan/myapp:1.0
```

**Conclusion:** Docker image commands cover the full image lifecycle — build, tag, pull/push, inspect, save/load, and remove — enabling portable, versioned image distribution.

---

## Q7. Explain all networking commands in detail.

### Definition (Wikipedia reference)

Docker **networking commands** are CLI commands used to create, inspect, connect, disconnect and remove container networks.

### Networking Commands

| Command | Description | Example |
|---|---|---|
| `docker network ls` | List networks | `docker network ls` |
| `docker network create` | Create a network | `docker network create mynet` |
| `docker network inspect` | Show network details | `docker network inspect mynet` |
| `docker network connect` | Connect a container to a network | `docker network connect mynet app1` |
| `docker network disconnect` | Disconnect a container | `docker network disconnect mynet app1` |
| `docker network rm` | Remove a network | `docker network rm mynet` |
| `docker network prune` | Remove unused networks | `docker network prune` |

### Detailed Explanations

- **`docker network ls`** — lists all networks with driver and scope. Defaults: `bridge`, `host`, `none`.
- **`docker network create`** — creates a user-defined network. Flags: `-d` (driver, e.g., `bridge`, `overlay`), `--subnet`, `--gateway`, `--ip-range`.
  ```bash
  docker network create -d bridge --subnet 192.168.100.0/24 mynet
  ```
- **`docker network inspect`** — shows connected containers, IP addresses, subnet, gateway.
- **`docker network connect`** — attaches a running container to an additional network (container gets another interface).
- **`docker network disconnect`** — detaches a container; `-f` forces it.
- **`docker network rm`** — deletes a user-defined network (fails if containers are attached).
- **`docker network prune`** — removes all unused user-defined networks.

### Example

```bash
docker network create --driver bridge appnet
docker run -d --name web1 --network appnet nginx
docker run -d --name web2 --network appnet nginx
docker network inspect appnet
docker exec -it web1 ping web2          # name resolution works
docker network disconnect appnet web2
docker network rm appnet
```

**Conclusion:** Docker networking commands let you create isolated virtual networks, attach containers, inspect addresses and clean up — the basis for secure container-to-container communication.

---

## Q8. Explain all volume commands in detail.

### Definition (Wikipedia reference)

Docker **volume commands** are CLI commands used to create, inspect, mount, list and remove volumes for persistent container storage.

### Volume Commands

| Command | Description | Example |
|---|---|---|
| `docker volume create` | Create a named volume | `docker volume create mydata` |
| `docker volume ls` | List volumes | `docker volume ls` |
| `docker volume inspect` | Show volume details (mountpoint) | `docker volume inspect mydata` |
| `docker volume rm` | Remove a volume | `docker volume rm mydata` |
| `docker volume prune` | Remove unused volumes | `docker volume prune` |

### Mounting Volumes

Volumes are attached at runtime using `-v` or `--mount`:

```bash
# Named volume
docker run -d --name db -v mydata:/var/lib/mysql mysql:8

# Bind mount (host directory)
docker run -d -v /home/user/site:/usr/share/nginx/html nginx

# Read-only bind mount
docker run -d -v /home/user/site:/usr/share/nginx/html:ro nginx

# Using --mount (explicit, recommended)
docker run -d --mount type=volume,src=mydata,dst=/var/lib/mysql mysql:8
docker run -d --mount type=bind,src=/home/user/site,dst=/usr/share/nginx/html nginx
```

### Detailed Explanations

- **`docker volume create`** — creates a named volume in `/var/lib/docker/volumes/` (Linux). Optional `-d` driver (e.g., `local`, `nfs`).
- **`docker volume ls`** — lists volumes; `-f dangling=true` shows unused ones.
- **`docker volume inspect`** — shows the volume's mountpoint, driver, labels and options.
- **`docker volume rm`** — deletes a volume; fails if it is in use by a container.
- **`docker volume prune`** — removes all unused volumes; use `-a` to also remove named ones not in use.
- **`-v` vs `--mount`:** `--mount` is more explicit and fails loudly if the source does not exist; `-v` silently creates a directory for bind mounts.

### Named Volume vs Bind Mount

| Point | Named Volume | Bind Mount |
|---|---|---|
| Location | Docker-managed | Any host path |
| Portable | Yes | No (host-dependent) |
| Permissions | Managed by Docker | Host permissions apply |
| Use case | Databases, persistent data | Development, config files |

### Example Workflow

```bash
docker volume create appdata
docker run -d --name app -v appdata:/app/data myapp:1.0
docker volume ls
docker volume inspect appdata
docker stop app && docker rm app
docker run -d --name app2 -v appdata:/app/data myapp:1.0   # data persists
docker volume rm appdata
```

**Conclusion:** Docker volume commands create, inspect, mount and clean persistent storage, ensuring data survives container restarts and removals — essential for stateful applications such as databases.
