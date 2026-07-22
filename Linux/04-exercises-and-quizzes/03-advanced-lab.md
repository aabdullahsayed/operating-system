# Lab 3 — Advanced Practice

Complete after finishing all of `03-advanced/`.

## Scenario

You're standing up a small internal web app on a fresh Ubuntu server:
containerized app, reverse-proxied, firewalled, monitored, and backed up
automatically.

## Tasks

- [ ] Write a `Dockerfile` for a tiny Python/Flask "hello world" app and
      build it as `mywebapp:1.0`
- [ ] Run it with `docker run -d --name mywebapp -p 5000:5000 mywebapp:1.0`
- [ ] Install nginx and configure it as a reverse proxy from port 80 to
      `127.0.0.1:5000`
- [ ] Configure `ufw` to allow only SSH (22) and HTTP (80), then enable it
- [ ] Write a systemd timer that curls a health-check endpoint every 5
      minutes and appends the result (with timestamp) to a log file
- [ ] Write a `set -euo pipefail` backup script that tars up
      `/etc/nginx` and stores a timestamped archive in `/var/backups/`,
      with a `trap` that cleans up any partial/temp files on failure
- [ ] Schedule that backup script with cron for 3 AM daily, logging
      output to a file
- [ ] Use `journalctl` and `ss -tulpn` to confirm nginx and your app are
      both healthy and listening on the expected ports
- [ ] Deliberately stop your Docker container and observe nginx's error
      response through `curl -v localhost` — then explain in your own
      words what happened at each layer (firewall → nginx → docker →
      app)

<details>
<summary>Solution sketch — Dockerfile</summary>

```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN pip install flask
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```
```python
# app.py
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello from inside a container!"

app.run(host="0.0.0.0", port=5000)
```
</details>

<details>
<summary>Solution sketch — nginx reverse proxy config</summary>

```nginx
server {
    listen 80;
    server_name _;
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
    }
}
```
</details>

<details>
<summary>Solution sketch — backup script</summary>

```bash
#!/bin/bash
set -euo pipefail
dest="/var/backups/nginx_$(date +%Y%m%d_%H%M%S).tar.gz"
tmp=$(mktemp)
trap 'rm -f "$tmp"' EXIT

tar -czf "$tmp" /etc/nginx
mv "$tmp" "$dest"
echo "Backup saved to $dest"
```
Cron line:
```
0 3 * * * /home/alice/backup_nginx.sh >> /home/alice/backup.log 2>&1
```
</details>

## Self-check quiz

**Q1.** Why does putting `ufw allow 80/tcp` matter separately from nginx being correctly configured?

<details><summary>Answer</summary>
The firewall and the application server operate at different layers —
nginx correctly listening on port 80 doesn't matter if the firewall
drops incoming traffic on that port before it ever reaches nginx. Both
need to be correctly configured for external traffic to reach the app.
</details>

**Q2.** If the Docker container is stopped, what HTTP behavior would you expect from nginx, and why?

<details><summary>Answer</summary>
nginx would return a 502 Bad Gateway, because it successfully receives
the request and tries to proxy it to `127.0.0.1:5000`, but nothing is
listening there anymore since the container (and the app inside it)
isn't running.
</details>

**Q3.** Why use `mktemp` + `trap` in the backup script instead of writing directly to the final destination path?

<details><summary>Answer</summary>
Writing to a temp file first and only `mv`-ing it to the final
destination on success avoids leaving a partial/corrupt backup file in
place if `tar` fails partway through. The `trap` ensures the temp file
is cleaned up regardless of whether the script succeeds or fails.
</details>

---
Continue to `04-capstone-project.md` to bring everything together.
