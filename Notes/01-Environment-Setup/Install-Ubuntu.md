# Installing Ubuntu

## What is it?
Ubuntu is a free, popular Linux distribution. It's the OS most servers, Docker containers, and cloud VMs run on — so as an SDE, you need a real Linux environment to practice in.

## Why care?
Most production code you write will eventually run on Linux (AWS, GCP, Azure servers are almost always Linux). If you only know Windows/Mac GUI, you'll be lost in production debugging.

## Options to get Ubuntu (pick one)
1. **WSL2 (Windows users, easiest)** — see `WSL.md`
2. **VirtualBox VM** — see `VirtualBox.md`
3. **Dual boot** — install alongside Windows (advanced, more setup, best performance)
4. **Cloud VM (free tier)** — spin up an Ubuntu instance on AWS/GCP/Oracle free tier, SSH into it

## Quick Steps (VirtualBox route)
1. Download Ubuntu ISO: https://ubuntu.com/download/desktop
2. Download VirtualBox: https://www.virtualbox.org
3. Create new VM → 4GB+ RAM, 25GB+ disk
4. Attach ISO → boot → follow installer → "Erase disk" only if it's a VM disk (not your real drive!)

## Verify install
```bash
lsb_release -a
uname -a
```

## Recommendation
If you're on Windows and just want to *practice*, use **WSL2** — it's faster to set up and integrates with your existing Windows tools (VS Code, terminal).
