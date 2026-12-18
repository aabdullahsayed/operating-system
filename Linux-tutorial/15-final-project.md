# 15 · Final Boss 🏆 (Capstone: Open the Serverville Bakery Website)

## 🎬 Story
The mayor announces: *"Serverville Bakery needs a website, running safely, surviving crashes, and watched over. You have one evening, Nova."*

Every district you've visited becomes a tool in this one project. Do it on a fresh VM with a snapshot.

---

## 🗺 The plan (each step names its chapter)

| Step | Goal | Chapter |
|------|------|---------|
| 1 | Create a dedicated user `baker` (no sudo, no login shell needed) | 06 |
| 2 | Make `/srv/bakery` owned by `baker` with sane permissions | 02, 06 |
| 3 | Install `python3` and `curl` | 08 |
| 4 | Create a tiny site (`index.html`) | 01 |
| 5 | Run it as a systemd service with auto-restart | 07 |
| 6 | Allow only SSH + the site port in the firewall | 11 |
| 7 | Write a health-check script | 12, 04 |
| 8 | Back up the site daily with tar + a timer/cron | 02, 07 |
| 9 | Break it, diagnose it, fix it | 13, 05 |
| 10 | Bonus: put it in a container with memory limits | 14 |

---

## 🛠 Walkthrough (try each step yourself first, then compare)

```bash
# 1-2. user + folder
sudo useradd -r -m -d /srv/bakery -s /usr/sbin/nologin baker
sudo chmod 750 /srv/bakery

# 3. packages
sudo apt update && sudo apt install -y python3 curl ufw

# 4. site
echo "<h1>Serverville Bakery: fresh bread daily</h1>" | sudo -u baker tee /srv/bakery/index.html

# 5. service
sudo tee /etc/systemd/system/bakery.service >/dev/null <<'EOF'
[Unit]
Description=Serverville Bakery site
After=network.target

[Service]
User=baker
WorkingDirectory=/srv/bakery
ExecStart=/usr/bin/python3 -m http.server 8080
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now bakery
curl -s localhost:8080

# 6. firewall (allow SSH first!)
sudo ufw allow 22/tcp && sudo ufw allow 8080/tcp && sudo ufw enable

# 7. health check
cat > ~/bakery-health.sh <<'EOF'
#!/bin/bash
set -u
if curl -fs http://localhost:8080 >/dev/null; then
  echo "$(date +%T) bakery OK"
else
  echo "$(date +%T) bakery DOWN" ; exit 1
fi
EOF
chmod +x ~/bakery-health.sh && ~/bakery-health.sh

# 8. backup (manual first, then schedule with cron: crontab -e)
sudo tar -czf ~/bakery-$(date +%F).tar.gz -C /srv bakery
#   cron line example (daily at 02:00):  0 2 * * * tar -czf /var/backups/bakery-$(date +\%F).tar.gz -C /srv bakery

# 9. break it
sudo pkill -f "http.server 8080"; sleep 3; ~/bakery-health.sh     # systemd brings it back
sudo chmod 000 /srv/bakery/index.html; curl -si localhost:8080 | head -n 1   # see the error
sudo chmod 644 /srv/bakery/index.html
journalctl -u bakery -n 20 --no-pager
```

---

## ✅ Definition of done
- [ ] `curl localhost:8080` shows the bakery page
- [ ] Killing the process → site returns within seconds
- [ ] Reboot → site still comes up
- [ ] `ss -tulpn` shows who listens; `ufw status` shows only 22 and 8080
- [ ] A backup file exists and `tar -tf` lists `bakery/index.html`
- [ ] You can explain each step using the chapter vocabulary

## 🚀 Where next?
You've covered the roadmap. To deepen: **Linux From Scratch**, the **LPIC-1 / RHCSA** syllabi, **Ansible** (automate this evening's work), **Kubernetes**, **eBPF/perf** for performance, and reading **LWN.net**. Keep a notes file of every problem you fix; that file *is* your experience.

> *"Everything is a file. Read the manuals. Don't `rm -rf /`."*  Nova now adds one line to the note: **"…and write your own story."**
