# 🐧 Welcome to Serverville
### Linux notes as a story, with hands-on labs (based on the [roadmap.sh Linux roadmap](https://roadmap.sh/linux))

---

## 🎬 The story

You are **Nova**. Last night the only sysadmin of **Serverville** quit and left a sticky note:

> *"Everything is a file. Read the manuals. Don't `rm -rf /`. Good luck. — Ex-admin"*

Serverville is a city built out of Linux. Every chapter of these notes is one **district** of that city. By the last chapter you will know every street, you will have fixed real problems, and you will run containers in the city's harbour.

---

## 🧭 The map (one chapter = one district)

| # | District | Roadmap topic | What you learn |
|---|----------|---------------|----------------|
| 01 | Terminal Town | Navigation Basics | move around, edit, PATH, redirects, sudo |
| 02 | The Warehouse | Working with Files | permissions, archives, copy, links |
| 03 | Pipe Plant | Text Processing | stdin/out/err, grep, awk, sort, pipes |
| 04 | City Hall Dashboard | Server Review | uptime, logs, services, memory, disk |
| 05 | Workers' Guild | Process Management | jobs, signals, priority, fork |
| 06 | Citizens Office | User Management | users, groups, sudo, permissions |
| 07 | The Power Plant | Service Management (systemd) | write and run your own service |
| 08 | The Market | Package Management | repos, install, remove, snap |
| 09 | Storage Docks | Disks and Filesystems | inodes, mounts, swap, LVM |
| 10 | The Gates | Booting Linux | firmware to login, boot logs |
| 11 | Highway Network | Networking | TCP/IP, subnets, DNS, firewall, SSH |
| 12 | Automation Lab | Shell Programming | variables, loops, conditionals |
| 13 | Detective Agency | Debugging | ping, traceroute, ss, tcpdump |
| 14 | The Harbour | Containerization | ulimit, cgroups, namespaces, Docker |
| 15 | Final Boss | Everything | one capstone project |

---

## 🧠 How to read these notes (brain-friendly rules)

1. **One chapter per sitting** (20–40 min). Stop when you feel full.
2. **Type every command yourself.** Copy-paste teaches your clipboard, typing teaches your brain.
3. **Predict, then run.** Before pressing Enter ask: "what do I think happens?"
4. **Break things on purpose** (inside the sandbox). Fixing your own mess is the best teacher.
5. **Next day, do the 🎯 Challenge without looking.** Recalling beats re-reading.

Each chapter has the same shape:

- 🎬 **Story**: why this district exists
- 📖 **Concepts**: told with analogies
- 🛠 **Hands-on lab**: commands to run
- 🧠 **Cheat-sheet**: tiny recap table
- 🎯 **Challenge**: test yourself

---

## 🏗 Set up your sandbox (do this once)

Never practise on a machine you care about. Pick one:

- **Easiest:** Windows → WSL2 (`wsl --install`), Mac → a free VM (UTM / VirtualBox), Linux → any spare VM.
- **Recommended distro:** Ubuntu or Debian (commands in these notes use `apt`; chapter 08 shows the others).
- **Tip:** take a VM snapshot now. If you wreck it, roll back.

Create your playground:

```bash
mkdir -p ~/serverville && cd ~/serverville
pwd        # should print /home/<you>/serverville
```

> ⚠️ **Rules of the sandbox:** commands with `sudo` change the whole system. Read them before running. Anything touching disks in this course uses **fake disks (files)**, never your real drive.

---

## 📅 Suggested pace

| Week | Chapters |
|------|----------|
| 1 | 01, 02, 03 |
| 2 | 04, 05, 06 |
| 3 | 07, 08, 09 |
| 4 | 10, 11 |
| 5 | 12, 13 |
| 6 | 14, 15 |

Ready? Open `01-navigation-basics.md`. 🚀
