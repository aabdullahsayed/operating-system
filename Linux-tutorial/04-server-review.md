# 04 · City Hall Dashboard 📊 (Server Review)

## 🎬 Story
Every morning the mayor asks: *"Is the city healthy?"* Nova has four gauges on the wall of City Hall: **how busy**, **who knocked on the door**, **which services are open**, and **how full the warehouses are**.

A good sysadmin checks these four before touching anything else.

---

## 📖 Concepts

### 1. Uptime and load
```bash
uptime
# 16:55:01 up 3 days, 2:10, 2 users, load average: 0.42, 0.50, 0.61
```
- **up** = how long since last boot.
- **load average** = three numbers: last 1, 5, 15 minutes. It is the average number of tasks running or waiting.
- Rule of thumb: compare load to **number of CPU cores** (`nproc`). Load 4 on a 4-core box = fully busy. Load 12 on 4 cores = long queue.
- Trend: first number bigger than the last = getting busier.

More views: `top` / `htop` (live), `w` (who is on and what they run).

### 2. Authentication logs: who knocked?
```bash
last -n 10                         # recent successful logins
sudo lastb -n 10                   # recent failed logins
sudo tail -n 50 /var/log/auth.log  # Debian/Ubuntu
sudo tail -n 50 /var/log/secure    # RHEL/Fedora
sudo journalctl -u ssh -n 50       # systemd way (service may be named sshd)
```
Look for: many "Failed password" from one IP (brute force), logins at odd hours, logins from new places.

### 3. Services running
```bash
systemctl list-units --type=service --state=running
systemctl --failed                 # what is broken?
ss -tulpn                          # which programs listen on which ports
```

### 4. Available memory and disk
```bash
free -h
```
Look at **available**, not "free". Linux uses spare RAM as cache (that is good!). `available` is what programs can really still get.

```bash
df -h            # disk space per filesystem
du -sh /var/*    # which folder is the hog?
df -i            # inodes (chapter 09)
```
Full disk is the #1 silent killer: databases stop, logs fail, logins break.

---

## 🛠 Hands-on lab: the 2-minute health check

```bash
echo "=== UPTIME ===";  uptime
echo "=== CORES ===";   nproc
echo "=== MEMORY ===";  free -h
echo "=== DISK ===";    df -h /
echo "=== FAILED SVCS ==="; systemctl --failed --no-pager
echo "=== LAST LOGINS ==="; last -n 5
echo "=== LISTENING ==="; ss -tuln | head
```
Now make load: open a second terminal and run `yes > /dev/null` (Ctrl+C to stop). Watch `uptime` and `top` in the first one. The `yes` process eats a CPU core.

Find the biggest folders in your home:
```bash
du -sh ~/* 2>/dev/null | sort -h | tail -n 5
```
Save the health check as a script (a taste of chapter 12):
```bash
nano ~/serverville/health.sh   # paste the echo lines above
chmod +x ~/serverville/health.sh && ~/serverville/health.sh
```

---

## 🧠 Cheat-sheet
| Gauge | Command | Healthy sign |
|-------|---------|--------------|
| Busy | `uptime` | load ≤ cores |
| Visitors | `last`, `lastb`, `/var/log/auth.log` | no strangers |
| Services | `systemctl --failed` | nothing failed |
| Memory | `free -h` | "available" not tiny |
| Disk | `df -h` | below ~85% |

## 🎯 Challenge
Write a one-liner that prints the 3 largest files/folders under `/var` (use `du`, `sort`, `head`/`tail`).
