# Containerization — Assignment 1
## Q1. Explain the concept of containerization. Differentiate between virtualization and containerization with examples.

### Definition (Wikipedia reference)

> **Containerization** — *"Containerization is a form of operating-system-level virtualization that packages an application and its dependencies into a self-contained unit called a container, which can run consistently across different computing environments."* (Wikipedia)

> **Virtualization** — *"Virtualization is the creation of a virtual version of something, such as an operating system, a server, a storage device or network resources."* (Wikipedia)

### Concept of Containerization

A **container** is a lightweight, standalone, executable package that includes:

- the **application code**,
- the **runtime** (e.g., Python, JVM, Node),
- **libraries and dependencies**,
- **configuration files**.

Containers share the **host OS kernel** but are isolated from each other using Linux features such as **namespaces** (isolation of processes, network, filesystem, users) and **cgroups** (resource limits for CPU, memory). Because they do not bundle a full operating system, containers are small (MBs), start in seconds, and are highly portable — "build once, run anywhere."

A container image is built from a **Dockerfile** (a recipe) and run as a **container** by a container engine such as Docker, containerd or Podman.

### Virtualization (Virtual Machines)

A **Virtual Machine (VM)** runs a complete **guest operating system** on top of a **hypervisor** (Type 1 or Type 2), which emulates hardware. Each VM has its own kernel, drivers and libraries, so VMs are isolated but heavy (GBs) and slow to boot.

### Diagram — Virtualization vs Containerization

<div style="font-family:Arial,sans-serif;margin:18px 0;display:flex;gap:26px;justify-content:center;flex-wrap:wrap;">
  <div style="width:250px;text-align:center;">
    <div style="border:2px solid #2980b9;border-radius:9px;overflow:hidden;">
      <div style="background:#2980b9;color:#fff;padding:5px;font-weight:bold;">Virtual Machines</div>
      <div style="padding:7px;background:#ecf0f1;font-size:12px;">App 1</div>
      <div style="padding:7px;background:#dfe6e9;font-size:12px;">Guest OS 1 (full)</div>
      <div style="padding:7px;background:#ecf0f1;font-size:12px;">App 2</div>
      <div style="padding:7px;background:#dfe6e9;font-size:12px;">Guest OS 2 (full)</div>
      <div style="padding:7px;background:#bdc3c7;font-size:12px;font-weight:bold;">Hypervisor</div>
      <div style="padding:7px;background:#95a5a6;color:#fff;font-size:12px;font-weight:bold;">Host OS</div>
      <div style="padding:7px;background:#7f8c8d;color:#fff;font-size:12px;font-weight:bold;">Hardware</div>
    </div>
    <div style="font-size:12px;color:#555;margin-top:5px;">Heavy, separate kernel per VM</div>
  </div>
  <div style="width:250px;text-align:center;">
    <div style="border:2px solid #27ae60;border-radius:9px;overflow:hidden;">
      <div style="background:#27ae60;color:#fff;padding:5px;font-weight:bold;">Containers</div>
      <div style="display:flex;gap:4px;padding:7px;background:#ecf0f1;">
        <div style="flex:1;font-size:11px;background:#fff;border-radius:4px;padding:4px;">App + libs</div>
        <div style="flex:1;font-size:11px;background:#fff;border-radius:4px;padding:4px;">App + libs</div>
      </div>
      <div style="padding:7px;background:#bdc3c7;font-size:12px;font-weight:bold;">Container Engine (Docker)</div>
      <div style="padding:7px;background:#95a5a6;color:#fff;font-size:12px;font-weight:bold;">Host OS (shared kernel)</div>
      <div style="padding:7px;background:#7f8c8d;color:#fff;font-size:12px;font-weight:bold;">Hardware</div>
    </div>
    <div style="font-size:12px;color:#555;margin-top:5px;">Lightweight, shared kernel</div>
  </div>
</div>

### Difference Table

| Point | Virtualization (VM) | Containerization |
|---|---|---|
| **Unit** | Virtual machine | Container |
| **OS** | Each VM has its own full guest OS | All containers share the host OS kernel |
| **Hypervisor** | Required | Not required |
| **Boot time** | Minutes | Seconds (or less) |
| **Size** | Gigabytes | Megabytes |
| **Performance** | Near-native but with overhead | Near-native, very low overhead |
| **Isolation** | Strong (hardware level) | Process level (namespaces) |
| **Density** | Few VMs per host | Many containers per host |
| **Portability** | Less portable (OS image) | Highly portable ("build once, run anywhere") |
| **Example** | VMware ESXi, VirtualBox, KVM, Hyper-V | Docker, Podman, containerd, Kubernetes |

**Examples:**

- **VM:** On a laptop, VirtualBox runs an Ubuntu VM with 2 GB RAM and its own kernel; it takes ~1 minute to boot.
- **Container:** `docker run nginx` starts an Nginx web server in under a second, sharing the host kernel.

**Conclusion:** Containerization is OS-level virtualization that packages an app with its dependencies and shares the host kernel, giving lightweight, fast, portable deployment — whereas virtual machines emulate complete hardware and run full guest operating systems, giving stronger isolation at the cost of size and speed.

---

## Q2. Describe the container lifecycle.

### Definition (Wikipedia reference)

> The **container lifecycle** refers to the sequence of states through which a container passes — from its creation from an image, through running, pausing and stopping, to its removal.

### Lifecycle States

A container moves through the following states:

1. **Created** — the container filesystem and metadata are prepared from an image, but no process is running yet (`docker create`).
2. **Running** — the main process is executing (`docker start` / `docker run`).
3. **Paused** — all processes in the container are frozen using cgroups freezer (`docker pause`).
4. **Stopped (Exited)** — the main process has terminated (`docker stop` sends SIGTERM, then SIGKILL; `docker kill`).
5. **Restarted** — stop + start (`docker restart`).
6. **Removed (Deleted)** — the container and its writable layer are deleted (`docker rm`).

### Lifecycle Diagram

<div style="font-family:Arial,sans-serif;text-align:center;margin:20px 0;font-size:13px;">
  <div style="display:inline-block;padding:9px 20px;border:2px solid #7f8c8d;border-radius:8px;background:#ecf0f1;font-weight:bold;">Image</div>
  <div style="margin:6px;color:#555;">&#8595; docker create</div>
  <div style="display:inline-block;padding:9px 20px;border:2px solid #2980b9;border-radius:8px;background:#d6eaf8;font-weight:bold;">Created</div>
  <div style="margin:6px;color:#555;">&#8595; docker start / run</div>
  <div style="display:inline-block;padding:9px 20px;border:2px solid #27ae60;border-radius:8px;background:#d5f5e3;font-weight:bold;">Running</div>
  <div style="display:flex;gap:30px;justify-content:center;margin:8px;">
    <div><div style="color:#555;">&#8595; docker pause</div><div style="display:inline-block;padding:7px 14px;border:2px solid #f39c12;border-radius:7px;background:#fdebd0;font-weight:bold;">Paused</div><div style="color:#555;">docker unpause &#8593;</div></div>
    <div><div style="color:#555;">&#8595; docker stop / kill</div><div style="display:inline-block;padding:7px 14px;border:2px solid #e74c3c;border-radius:7px;background:#fadbd8;font-weight:bold;">Stopped / Exited</div></div>
  </div>
  <div style="margin:4px;color:#555;">&#8595; docker rm</div>
  <div style="display:inline-block;padding:9px 20px;border:2px dashed #7f8c8d;border-radius:8px;background:#f8f9f9;font-weight:bold;">Removed</div>
</div>

### Explanation of Transitions

- **Create:** allocates a read-write layer over the image; container is not started.
- **Start/Run:** launches the container's main process (PID 1). `run` = `create` + `start`.
- **Pause/Unpause:** freezes/unfreezes processes without stopping them (used for migration or maintenance).
- **Stop:** graceful termination (SIGTERM, then SIGKILL after a timeout).
- **Kill:** immediate SIGKILL.
- **Restart:** stop and start again (respects restart policies such as `--restart=always`).
- **Remove:** deletes the container; volumes may be removed with `-v`.

**Conclusion:** A container's lifecycle is **Created → Running ↔ Paused → Stopped → Removed**, and each transition is controlled by a specific Docker command.

---

## Q3. What are the benefits of containerization?

### Definition (Wikipedia reference)

Containerization provides **operating-system-level virtualization** that packages an application with all its dependencies, delivering consistency, efficiency and portability.

### Benefits

1. **Portability — "Build once, run anywhere."** The same image runs identically on a laptop, test server and public cloud.
2. **Lightweight and fast.** Containers share the host kernel, so they are MB-sized and start in seconds.
3. **High density.** Many containers can run on one host compared with VMs, reducing hardware cost.
4. **Consistency.** Eliminates the "it works on my machine" problem because the environment travels with the app.
5. **Isolation.** Namespaces and cgroups isolate processes and limit CPU/memory, improving security and stability.
6. **Rapid scaling.** Containers can be scaled horizontally quickly; orchestrators like Kubernetes automate this.
7. **CI/CD friendly.** Immutable images make automated builds, testing and rollbacks reliable.
8. **Efficient resource utilisation.** No guest OS overhead means better CPU and memory use.
9. **Microservices support.** Each service can be packaged and deployed independently.
10. **Versioning and rollback.** Tagged images allow easy version control and rollback.

### Advantages over VMs (summary table)

| Benefit | Container | VM |
|---|---|---|
| Startup speed | Seconds | Minutes |
| Size | MB | GB |
| Kernel | Shared | Separate |
| Density | High | Low |
| Portability | Very high | Moderate |

**Conclusion:** Containerization gives lightweight, portable, consistent and scalable deployment, making it the foundation of modern DevOps and microservices.

---

## Q4. List all the commands for container lifecycle.

### Definition (Wikipedia reference)

Container lifecycle commands are the **Docker CLI commands** used to create, start, pause, stop, restart, inspect and remove containers.

### Lifecycle Commands Table

| Purpose | Command | Description |
|---|---|---|
| **Create** | `docker create <image>` | Create a container without starting it |
| **Run** | `docker run <image>` | Create and start a container |
| **Run (interactive)** | `docker run -it <image> /bin/bash` | Start with a terminal |
| **Run (detached)** | `docker run -d <image>` | Start in background |
| **Run (named)** | `docker run --name myapp <image>` | Give the container a name |
| **Run (port map)** | `docker run -p 8080:80 <image>` | Map host port to container port |
| **Start** | `docker start <container>` | Start an existing stopped container |
| **Stop** | `docker stop <container>` | Graceful stop (SIGTERM → SIGKILL) |
| **Kill** | `docker kill <container>` | Force stop (SIGKILL) |
| **Restart** | `docker restart <container>` | Restart a container |
| **Pause** | `docker pause <container>` | Freeze all processes |
| **Unpause** | `docker unpause <container>` | Resume frozen processes |
| **Rename** | `docker rename <old> <new>` | Rename a container |
| **List (running)** | `docker ps` | Show running containers |
| **List (all)** | `docker ps -a` | Show all containers |
| **Inspect** | `docker inspect <container>` | Show detailed JSON info |
| **Logs** | `docker logs <container>` | View container output |
| **Logs (follow)** | `docker logs -f <container>` | Stream logs live |
| **Top** | `docker top <container>` | Show running processes |
| **Stats** | `docker stats` | Live resource usage |
| **Exec** | `docker exec -it <container> /bin/bash` | Run a command inside a running container |
| **Attach** | `docker attach <container>` | Attach to main process |
| **Copy** | `docker cp <container>:/path ./local` | Copy files to/from container |
| **Port** | `docker port <container>` | Show port mappings |
| **Diff** | `docker diff <container>` | Show changed files |
| **Wait** | `docker wait <container>` | Block until container exits |
| **Remove** | `docker rm <container>` | Delete a stopped container |
| **Force remove** | `docker rm -f <container>` | Delete a running container |
| **Remove with volumes** | `docker rm -v <container>` | Delete container and anonymous volumes |
| **Prune** | `docker container prune` | Remove all stopped containers |

### Example Sequence

```bash
docker create --name web -p 8080:80 nginx   # Created
docker start web                            # Running
docker pause web                            # Paused
docker unpause web                          # Running
docker stop web                             # Stopped
docker restart web                          # Running again
docker rm -f web                            # Removed
```

**Conclusion:** Docker provides a complete set of lifecycle commands covering every transition from creation to removal, as summarised in the table above.
