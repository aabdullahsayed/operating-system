# 3.2 — System Administration

## systemd — managing services

Modern distros (Ubuntu, Debian, Fedora, RHEL...) use `systemd` to manage
services (formerly "daemons").

```bash
$ sudo systemctl start nginx           # start a service
$ sudo systemctl stop nginx              # stop a service
$ sudo systemctl restart nginx             # restart
$ sudo systemctl reload nginx                # reload config without full restart
$ sudo systemctl enable nginx                  # start automatically on boot
$ sudo systemctl disable nginx                   # don't start on boot
$ systemctl status nginx                           # check current status
$ systemctl is-active nginx                          # just "active" or "inactive"
$ systemctl list-units --type=service                  # list all services
```

## Writing your own systemd service

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Application
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=always
User=myapp

[Install]
WantedBy=multi-user.target
```

```bash
$ sudo systemctl daemon-reload      # tell systemd about the new/changed unit
$ sudo systemctl enable --now myapp   # enable on boot AND start it now
```

## Logs with journalctl

```bash
$ journalctl -u nginx              # logs for one service
$ journalctl -u nginx -f             # follow live, like tail -f
$ journalctl --since "1 hour ago"      # time-filtered logs
$ journalctl -p err                      # only error-level and above
$ journalctl -b                            # logs since last boot
```

## Disk and filesystem management

```bash
$ lsblk                     # list block devices (disks, partitions)
$ df -h                      # disk usage per mounted filesystem
$ du -sh /var/*                # size breakdown of subdirectories
$ mount /dev/sdb1 /mnt/data      # mount a partition
$ umount /mnt/data                 # unmount
$ fdisk -l                           # list partition tables (needs sudo)
```

Persistent mounts go in `/etc/fstab` so they survive reboots:
```
/dev/sdb1   /mnt/data   ext4   defaults   0   2
```

## Boot process (high level)

```
BIOS/UEFI → Bootloader (GRUB) → Kernel loads → initramfs →
systemd (PID 1) → targets/services start → login prompt
```

```bash
$ systemctl get-default       # which target (runlevel) boots by default
$ systemd-analyze blame          # see what's slowing down boot
```

## Kernel and modules

```bash
$ uname -r                # current kernel version
$ lsmod                     # list loaded kernel modules
$ modprobe module_name        # load a module
$ dmesg | tail -50              # recent kernel ring buffer messages
```

## Log files worth knowing

| Path | Contents |
|---|---|
| `/var/log/syslog` (Debian) | general system log |
| `/var/log/auth.log` | authentication attempts, sudo usage |
| `/var/log/dpkg.log` | package install/remove history |
| `/var/log/nginx/` | web server access/error logs |

## Try It Yourself

- [ ] Install and start nginx: `sudo apt install -y nginx && sudo systemctl enable --now nginx`
- [ ] Check its status with `systemctl status nginx`
- [ ] Watch its logs live with `journalctl -u nginx -f` (Ctrl+C to stop)
- [ ] Write a minimal custom systemd service that runs `sleep infinity`,
      enable it, and confirm with `systemctl status`
- [ ] Run `df -h` and `du -sh /var/log` to see current disk usage

## Quiz

**Q1. What's the difference between `systemctl restart` and `systemctl reload`?**

<details>
<summary>Show answer</summary>
`restart` fully stops and starts the service, causing a brief outage.
`reload` asks the service to re-read its configuration without dropping
existing connections/processes — not all services support it.
</details>

**Q2. Why must you run `systemctl daemon-reload` after editing a unit file?**

<details>
<summary>Show answer</summary>
systemd caches unit file definitions in memory. `daemon-reload` tells it
to re-scan and re-parse unit files on disk so your changes actually take
effect the next time the service starts.
</details>

**Q3. What's the quickest way to see only error-level logs for a service from the last hour?**

<details>
<summary>Show answer</summary>
`journalctl -u servicename -p err --since "1 hour ago"`
</details>

---
Next: `03-advanced-networking.md`
