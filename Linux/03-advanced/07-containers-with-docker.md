# 3.7 — Containers with Docker

## What containers actually are

Containers are **not** lightweight VMs. They're regular processes on
the host, isolated using Linux kernel features:

- **namespaces** — isolate what a process can *see* (PIDs, network,
  mounts, hostname)
- **cgroups** (control groups) — limit what a process can *use* (CPU,
  memory, I/O)

This is why containers start in milliseconds (no separate OS boot) but
share the host kernel (Windows containers can't run on a Linux host
kernel and vice versa).

## Basic Docker commands

```bash
$ docker run hello-world              # pull + run a test image
$ docker run -it ubuntu bash            # interactive shell in a container
$ docker ps                               # list running containers
$ docker ps -a                              # list ALL containers, including stopped
$ docker images                               # list downloaded images
$ docker stop <container_id>                    # stop a running container
$ docker rm <container_id>                        # remove a stopped container
$ docker rmi <image_id>                             # remove an image
$ docker logs -f <container_id>                       # follow container logs
$ docker exec -it <container_id> bash                   # shell into a RUNNING container
```

## Running with options

```bash
$ docker run -d --name myapp -p 8080:80 -v /host/data:/data nginx
```

- `-d` — detached (background)
- `--name` — give it a friendly name instead of a random one
- `-p 8080:80` — map host port 8080 → container port 80
- `-v /host/data:/data` — bind-mount a host directory into the container

## Dockerfile — building your own image

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

EXPOSE 8000
CMD ["python", "app.py"]
```

```bash
$ docker build -t myapp:1.0 .
$ docker run -d -p 8000:8000 myapp:1.0
```

Each instruction (`FROM`, `RUN`, `COPY`...) creates a cached layer —
ordering matters: put things that change rarely (dependencies) *before*
things that change often (your source code) so rebuilds are fast.

## docker-compose — multi-container apps

`docker-compose.yml`:

```yaml
services:
  web:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
    environment:
      - DATABASE_URL=postgres://db:5432/mydb

  db:
    image: postgres:16
    environment:
      - POSTGRES_PASSWORD=secret
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

```bash
$ docker compose up -d          # start all services in background
$ docker compose logs -f web      # follow one service's logs
$ docker compose down                # stop and remove everything
```

## Cleaning up

```bash
$ docker system df               # see disk space used by Docker
$ docker container prune           # remove all stopped containers
$ docker image prune -a              # remove all unused images
$ docker system prune -a --volumes     # nuke everything unused (careful!)
```

## Try It Yourself

- [ ] Run `docker run -it ubuntu bash`, install `curl` inside it, then
      `exit` and confirm with `docker ps -a` that it stopped (not deleted)
- [ ] Write a Dockerfile for a simple script (Python or Bash) that
      prints "Hello from a container" and build/run it
- [ ] Run an nginx container mapping host port 8080 to container port 80,
      then `curl localhost:8080` to confirm it's serving
- [ ] Write a `docker-compose.yml` with two services (e.g. your app +
      Redis) and bring it up with `docker compose up -d`
- [ ] Clean up everything with `docker compose down` and `docker system prune`

<details>
<summary>Minimal Dockerfile solution</summary>

```dockerfile
FROM ubuntu:24.04
CMD ["echo", "Hello from a container"]
```
```bash
$ docker build -t hello .
$ docker run hello
```
</details>

## Quiz

**Q1. Why do containers start so much faster than virtual machines?**

<details>
<summary>Show answer</summary>
Containers are isolated processes sharing the host's existing kernel —
they don't boot a separate operating system. VMs boot a full guest OS
and kernel, which takes much longer and consumes far more resources.
</details>

**Q2. In a Dockerfile, why should `COPY requirements.txt .` and `RUN pip install` come before `COPY . .`?**

<details>
<summary>Show answer</summary>
Docker caches each layer and only rebuilds layers after the first one
that changed. Dependencies change far less often than application source
code, so installing them first means most rebuilds can reuse the cached
dependency layer instead of reinstalling everything on every code change.
</details>

**Q3. What Linux kernel features actually provide container isolation and resource limits?**

<details>
<summary>Show answer</summary>
Namespaces provide isolation (each container gets its own view of PIDs,
network interfaces, mounts, hostname, etc.), and cgroups (control
groups) enforce resource limits (CPU, memory, I/O) on the container's
processes.
</details>

---
🎉 **Advanced stage complete!** You've covered the full path from
navigating a filesystem to running containerized, monitored, automated,
hardened Linux systems. Head to
`04-exercises-and-quizzes/03-advanced-lab.md` and finish with the
`04-capstone-project.md`.
