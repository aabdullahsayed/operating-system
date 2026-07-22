# Capstone Project — Build a Monitored, Self-Healing Mini Service

This ties together every stage of the guide into one project. No
hand-holding solutions this time — just requirements. Use everything
you've learned; refer back to earlier chapters as needed.

## Requirements

Build and deploy a small service on a Linux box (VM, cloud instance, or
Docker container) that satisfies **all** of the following:

### 1. The application
- [ ] A simple HTTP app (any language) exposing:
  - `GET /` → returns some JSON payload
  - `GET /health` → returns `200 OK` if healthy

### 2. Containerization
- [ ] Packaged as a Docker image with a proper multi-stage or slim
      `Dockerfile`
- [ ] Runs as a **non-root user** inside the container

### 3. Process supervision
- [ ] Managed by systemd (either the container itself via a
      `.service` unit calling `docker run`, or `Restart=always` on the
      systemd unit) so it restarts automatically if it crashes

### 4. Networking & security
- [ ] Reverse-proxied through nginx on port 80
- [ ] `ufw` firewall allowing only SSH and HTTP
- [ ] SSH hardened: no root login, no password auth

### 5. Monitoring
- [ ] A systemd timer (or cron job) that hits `/health` every minute
      and logs the result with a timestamp
- [ ] If 3 consecutive health checks fail, the script should
      automatically restart the service and log that it did so

### 6. Backups & automation
- [ ] A nightly cron job or systemd timer that backs up the app's
      config/data directory to a timestamped archive
- [ ] Old backups older than 7 days are automatically deleted

### 7. Observability
- [ ] You can answer, using only command-line tools, within 60 seconds:
  - Is the service currently up?
  - What's its memory/CPU usage?
  - What were the last 5 health-check results?
  - When was the last successful backup?

## Self-assessment checklist

Once built, verify by intentionally breaking things:

- [ ] Kill the app process manually — does systemd restart it?
- [ ] Stop the Docker container — does your health-check/auto-restart
      logic catch it and recover within a few minutes?
- [ ] Fill the disk with junk files — does anything alert you, or does
      it fail silently? (If silently, that's a gap — go add disk-space
      monitoring to your health-check script.)
- [ ] Try SSH login as root — confirm it's rejected
- [ ] Try connecting to a port other than 22/80 — confirm `ufw` blocks it

## What "done" looks like

You should be able to write a short paragraph (or say out loud) walking
through: how a request flows from the internet to your app (firewall →
nginx → docker → app), how the system detects and recovers from a
crash, and where you'd look first if someone said "the site is down."

If you can do that confidently, you've internalized the material in
this entire guide — congratulations. 🎉

---
For quick command lookups going forward, see `../05-cheatsheets/`.
