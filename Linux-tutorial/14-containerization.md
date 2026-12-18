# 14 · The Harbour 🐳 (Containerization)

## 🎬 Story
At the **Harbour**, cargo ships once carried loose goods and chaos reigned. Then came the **standard shipping container**: pack once, ship anywhere, no mixing with other cargo.

Linux containers do the same for programs. Nova discovers the harbour has no magic: just **four kernel features** she already half-knows. **Namespaces** (what you can see), **cgroups** (how much you can use), **ulimits** (per-process caps) and an **image** (the packed cargo). A container is *a normal process in a cleverly built box*.

---

## 📖 Concepts

### 1. ulimits: per-process limits
Caps on resources for a process (and its children).
```bash
ulimit -a            # all limits for this shell
ulimit -n            # max open files (default often 1024)
ulimit -n 4096       # raise for this shell (up to the hard limit)
ulimit -u            # max user processes
```
Soft limit = current cap; hard limit = ceiling. Permanent settings: `/etc/security/limits.conf` or, for services, `LimitNOFILE=` in a systemd unit. Classic error: *"Too many open files"* → raise `nofile`.

### 2. cgroups: a budget for a group of processes
**Control groups** limit and account CPU, memory, I/O, and process count for a *group*.
```
/sys/fs/cgroup/        (cgroup v2: one unified tree)
  memory.max  cpu.max  pids.max  io.max
```
systemd uses them for every service. Use it directly:
```bash
systemd-run --scope -p MemoryMax=50M -p CPUQuota=20% bash
systemd-cgls            # tree of cgroups
systemd-cgtop           # live usage per group
```
If a process exceeds `memory.max`, the kernel's OOM killer stops it, and only inside that group.

### 3. Namespaces: separate views
Each namespace gives a process its own private copy of something:
| Namespace | Isolates |
|-----------|----------|
| pid | process IDs (your process thinks it's PID 1) |
| net | network interfaces, routes, ports |
| mnt | mount points / root filesystem |
| uts | hostname |
| ipc | shared memory, queues |
| user | UIDs (root inside = nobody outside) |
| cgroup | cgroup view |

> **Container = process + namespaces + cgroups + restricted root filesystem (image layers).** Unlike a VM there is **no separate kernel**; containers share the host's kernel (fast, lightweight, but weaker isolation than a VM).

### 4. Container runtime
The program that does the heavy lifting: pulls images, sets up namespaces/cgroups, starts the process.
- **runc / crun**: low-level, follows the OCI standard.
- **containerd / CRI-O**: manage images and container lifecycles (Kubernetes uses these).
- **Docker / Podman**: friendly tools on top. **Podman** is daemonless and can run rootless.

### 5. Docker essentials
- **Image**: read-only template (built in layers). **Container**: a running instance of it.
- **Dockerfile**: the recipe. **Registry**: image store (Docker Hub).
```bash
docker run --rm -it alpine sh            # run a throwaway container
docker run -d --name web -p 8080:80 nginx   # detached, publish port
docker ps ; docker ps -a
docker logs -f web
docker exec -it web sh                    # enter a running container
docker stop web && docker rm web
docker images ; docker pull ubuntu:24.04
docker run -d --memory=100m --cpus=0.5 nginx   # cgroup limits through Docker
docker stats
```
Minimal Dockerfile:
```dockerfile
FROM alpine:3.20
RUN apk add --no-cache python3
COPY app.py /app/app.py
CMD ["python3", "/app/app.py"]
```
`docker build -t myapp .` then `docker run --rm myapp`.

---

## 🛠 Hands-on lab

### A. ulimit
```bash
ulimit -n                       # note the value
( ulimit -n 20; for i in {1..30}; do exec {fd}<>/dev/null; done ) 2>&1 | tail -n 1   # hits the limit
```
(Runs in a subshell so your terminal stays untouched.)

### B. A container with no Docker (namespaces by hand)
```bash
sudo unshare --pid --fork --mount-proc --uts bash
hostname container-demo ; hostname       # changed only inside
ps aux                                    # almost empty; bash is PID 1!
exit
hostname                                  # host unchanged
```

### C. cgroup limit
```bash
sudo systemd-run --scope -p MemoryMax=30M -p MemorySwapMax=0 \
  python3 -c "x = bytearray(200*1024*1024); print('allocated')"
```
Expected: the process is killed (the limit works). Compare with a run without `-p MemoryMax`.

### D. Docker (install: `sudo apt install -y docker.io`, then `sudo usermod -aG docker $USER` and re-login)
```bash
docker run --rm hello-world
docker run -d --name web -p 8080:80 nginx
curl -s localhost:8080 | head -n 5
docker exec web cat /etc/os-release | head -n 2
docker stats --no-stream
docker stop web && docker rm web
```
Spot the link back: `ps aux | grep nginx` on the **host** shows the container's processes as normal processes.

---

## 🧠 Cheat-sheet
| Idea | Tool |
|------|------|
| Per-process limits | `ulimit`, `LimitNOFILE=` |
| Group resource budget | cgroups: `systemd-run -p MemoryMax=…` |
| Isolated views | namespaces: `unshare`, `lsns`, `nsenter` |
| Image runtime | runc / containerd / Podman / Docker |
| Container ≠ VM | shared kernel, isolated processes |

## 🎯 Challenge
Run an `alpine` container limited to 64 MB RAM and 0.5 CPU, find its PID on the host with `docker inspect -f '{{.State.Pid}}' <name>`, and list its namespaces using `sudo ls -l /proc/<PID>/ns`.
