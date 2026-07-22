# 3.4 — Security and Hardening

## SSH hardening

`/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
Port 2222
AllowUsers alice bob
MaxAuthTries 3
```

```bash
$ sudo sshd -t                    # validate config syntax before restarting!
$ sudo systemctl restart sshd
```

> Test SSH config changes in a **second terminal session** before
> closing your current one — a typo can lock you out entirely.

## Fail2ban — block brute-force attempts

```bash
$ sudo apt install fail2ban
$ sudo systemctl enable --now fail2ban
$ sudo fail2ban-client status sshd       # see currently banned IPs
```

Fail2ban watches log files (e.g. `/var/log/auth.log`) for repeated
failed login attempts and temporarily firewalls the offending IP.

## Principle of least privilege

- Don't run services as `root` unless absolutely necessary — give them
  a dedicated system user
- Use `sudo` for specific commands rather than granting full root shells
- Restrict `sudoers` entries to exactly the commands needed:
  ```
  alice ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart myapp
  ```

## File integrity and auditing

```bash
$ sudo apt install aide         # Advanced Intrusion Detection Environment
$ sudo aideinit                   # build the initial file-integrity database
$ sudo aide --check                 # compare current state vs baseline
```

```bash
$ last                    # recent login history
$ lastb                     # recent FAILED login attempts
$ who                         # currently logged-in users
$ w                             # who's logged in + what they're doing
```

## Keeping systems patched

```bash
$ sudo apt update && sudo apt upgrade -y        # apply available patches
$ sudo apt install unattended-upgrades            # automate security patches
$ sudo dpkg-reconfigure --priority=low unattended-upgrades
```

## Auditing open ports and exposure

```bash
$ ss -tulpn                     # what's actually listening
$ sudo nmap -sT -p- localhost     # scan all TCP ports on yourself
$ sudo ufw status verbose           # confirm firewall rules match intent
```

## File permission auditing

```bash
$ find / -perm -4000 -type f 2>/dev/null     # find all setuid binaries (potential risk)
$ find / -writable -type d 2>/dev/null         # find world-writable directories
$ find / -nouser -o -nogroup 2>/dev/null         # files owned by deleted users/groups
```

## Basics of defense-in-depth (a mental checklist)

1. **Minimize attack surface** — disable unused services, close unused ports
2. **Authenticate strongly** — SSH keys, not passwords; MFA where possible
3. **Least privilege** — narrow sudo rules, dedicated service users
4. **Patch promptly** — automate security updates
5. **Monitor** — fail2ban, log review, `journalctl`, intrusion detection
6. **Backup** — encrypted, tested, off-host backups (security isn't just prevention)

## Try It Yourself

- [ ] Edit `sshd_config` to disable root login and password auth
      (validate with `sshd -t` before restarting!)
- [ ] Install and enable `fail2ban`, check its status for the `sshd` jail
- [ ] Run `find / -perm -4000 -type f 2>/dev/null` and inspect the list
      of setuid binaries on your system
- [ ] Run `last` and `lastb` to review login history
- [ ] Write a narrow sudoers rule allowing a specific user to restart
      only one service, without a password

<details>
<summary>Sample sudoers line</summary>

```
# Add via `sudo visudo`
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart myapp.service
```
</details>

## Quiz

**Q1. Why should you test a new SSH config in a second session before closing your current one?**

<details>
<summary>Show answer</summary>
If the new configuration has an error or an unintended restriction
(e.g. locks out password auth before your key is confirmed working), you
could get disconnected with no way to reconnect. A second open session
gives you a way back in to fix the mistake.
</details>

**Q2. What does the principle of least privilege mean in practice for a web service?**

<details>
<summary>Show answer</summary>
Running the service under a dedicated, unprivileged system user (not
root) with only the file/network permissions it actually needs — so that
if the service is compromised, the attacker's access is limited rather
than gaining full system control.
</details>

**Q3. Name two of the "defense-in-depth" layers listed and what each protects against.**

<details>
<summary>Show answer</summary>
Any two of: minimizing attack surface (fewer entry points to exploit),
strong authentication (harder to gain unauthorized access), least
privilege (limits blast radius of a compromise), patching (closes known
vulnerabilities), monitoring (detects intrusions in progress), and
backups (recovery even if prevention fails).
</details>

---
Next: `05-performance-and-monitoring.md`
