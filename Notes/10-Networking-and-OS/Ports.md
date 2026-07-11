# Ports

## What is it?
A **port** is a 16-bit number (0–65535) that identifies a specific service/process on a machine, layered on top of an IP address — the IP gets you to the machine, the port gets you to the right application on it.

## Why care?
"Port already in use," choosing which port to run your dev server on, firewall rules, load balancer configs — ports are everywhere in day-to-day dev work.

## Port ranges
| Range | Category |
|---|---|
| 0–1023 | **Well-known ports** (require root/admin to bind) — e.g. 80 (HTTP), 443 (HTTPS), 22 (SSH), 3306 (MySQL) |
| 1024–49151 | **Registered ports** — commonly used by specific apps (5432 Postgres, 6379 Redis, 27017 MongoDB, 3000/8080 common dev servers) |
| 49152–65535 | **Dynamic/ephemeral ports** — temporarily assigned by the OS for outgoing connections |

## Common commands
```bash
lsof -i :3000                 # what's using port 3000?
netstat -tulpn | grep 3000     # alternative way (older tool)
ss -tulpn | grep 3000            # modern replacement for netstat
kill -9 $(lsof -t -i:3000)       # kill whatever's using port 3000
```

## Binding to privileged ports
```bash
sudo python3 -m http.server 80    # needs sudo — port 80 is < 1024
python3 -m http.server 8080         # no sudo needed — port 8080 is unprivileged
```
This is exactly why production web servers often run on port 8080/3000 internally, with a reverse proxy (Nginx) handling port 80/443 and forwarding to the app.

## Practical example
Docker's `-p 8080:80` flag maps your host machine's port 8080 to the container's internal port 80 — this is literally OS-level port mapping/forwarding, made possible because containers get their own network namespace (see `14-SDE-Use-Cases/How-Docker-Uses-Namespaces.md`).
