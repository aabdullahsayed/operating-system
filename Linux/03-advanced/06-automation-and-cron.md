# 3.6 — Automation and Cron

## Cron — scheduled recurring tasks

```bash
$ crontab -e          # edit your personal crontab
$ crontab -l            # list your current cron jobs
$ crontab -r              # remove all your cron jobs (careful!)
```

Cron syntax:

```
 ┌───────────── minute (0-59)
 │ ┌───────────── hour (0-23)
 │ │ ┌───────────── day of month (1-31)
 │ │ │ ┌───────────── month (1-12)
 │ │ │ │ ┌───────────── day of week (0-6, Sunday=0)
 │ │ │ │ │
 * * * * *  command-to-run
```

Examples:

```bash
0 2 * * *        /home/alice/backup.sh          # every day at 2:00 AM
*/15 * * * *      /home/alice/healthcheck.sh       # every 15 minutes
0 9 * * 1-5         /home/alice/report.sh              # weekdays at 9 AM
0 0 1 * *              /home/alice/monthly_cleanup.sh      # 1st of every month, midnight
```

> Cron jobs run with a minimal environment — no `$PATH` from your login
> shell, no user-specific aliases. Always use **absolute paths** to
> scripts and binaries inside cron jobs, and redirect output to a log
> file so failures aren't silently lost:
> ```
> 0 2 * * * /home/alice/backup.sh >> /home/alice/backup.log 2>&1
> ```

## systemd timers — the modern alternative to cron

`/etc/systemd/system/backup.service`:
```ini
[Unit]
Description=Run backup script

[Service]
ExecStart=/home/alice/backup.sh
```

`/etc/systemd/system/backup.timer`:
```ini
[Unit]
Description=Run backup daily at 2am

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
$ sudo systemctl enable --now backup.timer
$ systemctl list-timers                     # see all scheduled timers + next run time
```

Advantages of timers over cron: integrated logging via `journalctl`,
dependency ordering (`After=network.target`), and `Persistent=true`
catches up on missed runs after downtime (e.g. laptop was off).

## `at` — run something once, in the future

```bash
$ echo "/home/alice/cleanup.sh" | at 23:00       # run once tonight at 11 PM
$ atq                                                # list pending at jobs
$ atrm 3                                               # cancel job number 3
```

## Configuration management (a preview)

For managing many servers consistently, dedicated tools exist beyond
shell scripts:

| Tool | Style |
|---|---|
| **Ansible** | agentless, YAML playbooks over SSH |
| **Puppet** | agent-based, declarative DSL |
| **Terraform** | infrastructure provisioning (not config *inside* a server) |

A minimal Ansible task, for context:

```yaml
- name: Ensure nginx is installed and running
  hosts: webservers
  become: true
  tasks:
    - name: install nginx
      apt:
        name: nginx
        state: present
    - name: start nginx
      service:
        name: nginx
        state: started
        enabled: true
```

## Try It Yourself

- [ ] Write a script `backup.sh` that copies a folder to a `backups/`
      directory with a timestamped name
- [ ] Add a cron job that runs it every day at 2 AM, with output logged
      to a file
- [ ] Convert the same job into a systemd service + timer pair, enable
      it, and confirm with `systemctl list-timers`
- [ ] Schedule a one-off task with `at` for 5 minutes from now

<details>
<summary>Sample backup.sh</summary>

```bash
#!/bin/bash
set -euo pipefail
src="/home/alice/data"
dest="/home/alice/backups/backup_$(date +%Y%m%d_%H%M%S)"
mkdir -p "$(dirname "$dest")"
cp -r "$src" "$dest"
echo "Backup complete: $dest"
```
</details>

## Quiz

**Q1. Why should cron jobs use absolute paths instead of relying on `$PATH`?**

<details>
<summary>Show answer</summary>
Cron runs jobs with a minimal environment that doesn't include your
interactive login shell's `$PATH` or aliases, so a command that works
fine when you type it manually can fail silently under cron unless you
specify the full path to the script/binary.
</details>

**Q2. What does `Persistent=true` do in a systemd timer, that plain cron doesn't do by default?**

<details>
<summary>Show answer</summary>
It ensures that if the scheduled run was missed (e.g. the machine was
powered off at 2 AM), the timer will trigger the job as soon as the
system is back up, rather than simply waiting silently for the next
scheduled time.
</details>

**Q3. What's the key difference between `cron`/`at` and a tool like Ansible?**

<details>
<summary>Show answer</summary>
Cron and `at` schedule *when* a script runs on a single machine. Ansible
(and similar config management tools) describe the *desired state* of
one or many machines and apply/enforce it — a fundamentally different
job of consistent provisioning/configuration across a fleet, not just
scheduling.
</details>

---
Next: `07-containers-with-docker.md`
