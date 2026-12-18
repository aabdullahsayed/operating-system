# 07 · The Power Plant ⚡ (Service Management with systemd)

## 🎬 Story
The Power Plant keeps the city's utilities (web server, database, SSH) running 24/7. Its chief engineer is **systemd**, the very first worker (PID 1). Nova's job: ask systemd to start, stop, and watch services, and eventually **build a brand-new service** from scratch.

---

## 📖 Concepts

### 1. The vocabulary
- **Unit** = something systemd manages. Types: `.service`, `.timer`, `.socket`, `.mount`, `.target`.
- **Service** = a long-running program (daemon).
- **Target** = a group of units reached at boot (like `multi-user.target`).
- Unit files live in `/etc/systemd/system/` (yours) and `/usr/lib/systemd/system/` (packages').

### 2. Start / stop / status
```bash
systemctl status ssh                 # state + last log lines
sudo systemctl start ssh             # now
sudo systemctl stop ssh
sudo systemctl restart ssh           # stop then start
sudo systemctl reload ssh            # re-read config without dropping users
sudo systemctl enable ssh            # start at every boot
sudo systemctl disable ssh
sudo systemctl enable --now ssh      # both at once
systemctl is-active ssh ; systemctl is-enabled ssh
```
(Service may be `sshd` on Fedora/RHEL.)

**Two separate ideas:** *active* = running now. *enabled* = starts at boot. A service can be one without the other.

### 3. Checking service logs
systemd collects logs in **journald**.
```bash
journalctl -u ssh                    # this service
journalctl -u ssh -f                 # follow live
journalctl -u ssh --since "1 hour ago"
journalctl -u ssh -p err             # errors only
journalctl -b                        # this boot
```

### 4. Creating a new service
A unit file has three parts:
```ini
[Unit]
Description=What this does
After=network.target          # start after the network is up

[Service]
ExecStart=/path/to/program    # the command (absolute path!)
Restart=on-failure            # auto-restart if it crashes
User=nova                     # run as this user (not root)

[Install]
WantedBy=multi-user.target    # what 'enable' hooks into
```
After editing: `sudo systemctl daemon-reload`.

---

## 🛠 Hands-on lab: build "heartbeat.service"

1. The program (a script that writes a line every 5 seconds):
```bash
sudo tee /usr/local/bin/heartbeat.sh >/dev/null <<'EOF'
#!/bin/bash
while true; do
  echo "Serverville is alive at $(date +%T)"
  sleep 5
done
EOF
sudo chmod +x /usr/local/bin/heartbeat.sh
```
2. The unit file:
```bash
sudo tee /etc/systemd/system/heartbeat.service >/dev/null <<'EOF'
[Unit]
Description=Serverville heartbeat

[Service]
ExecStart=/usr/local/bin/heartbeat.sh
Restart=always

[Install]
WantedBy=multi-user.target
EOF
```
3. Run it:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now heartbeat
systemctl status heartbeat --no-pager
journalctl -u heartbeat -f          # watch lines appear (Ctrl+C)
```
4. Test the auto-restart:
```bash
sudo pkill -f heartbeat.sh          # kill it
sleep 3 ; systemctl status heartbeat --no-pager   # systemd revived it!
```
5. Cleanup:
```bash
sudo systemctl disable --now heartbeat
sudo rm /etc/systemd/system/heartbeat.service /usr/local/bin/heartbeat.sh
sudo systemctl daemon-reload
```

---

## 🧠 Cheat-sheet
| Task | Command |
|------|---------|
| State | `systemctl status x` |
| Start/stop now | `start` / `stop` / `restart` |
| Boot behaviour | `enable` / `disable` |
| After editing a unit | `daemon-reload` |
| Logs | `journalctl -u x -f` |
| What's broken | `systemctl --failed` |

## 🎯 Challenge
Make a service that runs a script writing the date to `/tmp/clock.txt` once a minute, with `Restart=on-failure`. Bonus: research **`.timer` units** and replace the loop with a timer.
