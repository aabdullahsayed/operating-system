# 0.1 — Getting Started

Before touching a single command, you need somewhere safe to practice.

## Option A: You already have Linux/macOS/WSL

Just open a terminal. You're ready — skip to `01-beginner/`.

## Option B: You're on Windows without WSL

1. Open PowerShell as Administrator.
2. Run:
   ```
   wsl --install
   ```
3. Restart when prompted, then open "Ubuntu" from the Start menu.

## Option C: You want a disposable sandbox (recommended for this course)

If you have Docker installed, this gives you a throwaway Linux box you
can destroy and recreate any time you break something (you will, and
that's the point):

```bash
$ docker run -it --rm ubuntu:24.04 bash
```

Every time you exit and re-run this, you get a brand-new clean system.
Perfect for the exercises in this guide, especially the ones involving
package installs or permission changes.

## Option D: A cloud VM

Any $5/month VPS (DigitalOcean, Linode, AWS Lightsail, Oracle free tier)
running Ubuntu or Debian works great too.

## Try It Yourself

- [ ] Open a terminal using whichever option applies to you
- [ ] Run `whoami` and note the output
- [ ] Run `uname -a` and note the output
- [ ] Run `pwd` and note the output

<details>
<summary>What should I be seeing?</summary>

- `whoami` → your current username (e.g. `root` or `ubuntu`)
- `uname -a` → kernel name, hostname, kernel version, architecture
- `pwd` → your current directory, usually `/root` or `/home/yourname`

If any of these commands say "command not found," something is wrong
with your environment setup — try Option C (Docker) instead.
</details>

## Quiz

**Q1. What does `pwd` stand for?**

<details>
<summary>Show answer</summary>
Print Working Directory — it shows you where you currently are in the
filesystem.
</details>

**Q2. Why is a Docker container a good place to practice Linux commands?**

<details>
<summary>Show answer</summary>
Because it's isolated and disposable — if you break something (delete
the wrong file, mess up permissions, etc.) you can just destroy the
container and start a fresh one in seconds, with zero risk to your real
machine.
</details>

---
Next: `01-beginner/01-introduction-to-linux.md`
