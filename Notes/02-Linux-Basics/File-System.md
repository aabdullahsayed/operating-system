# Linux File System

## What is it?
Unlike Windows (`C:\`, `D:\`), Linux has **one single tree** starting at `/` (root). Everything — disks, USB drives, devices — gets "mounted" somewhere under `/`.

## Why care?
Config files, logs, binaries — everything you'll touch as an SDE lives at predictable paths. Knowing this tree means you're never lost on a server.

## Key directories
| Path | Contains |
|---|---|
| `/` | root of everything |
| `/home/<user>/` | your personal files (like `C:\Users\you`) |
| `/etc/` | system-wide config files |
| `/bin`, `/usr/bin` | executable programs |
| `/var/log/` | log files — **first place to check when debugging** |
| `/tmp/` | temporary files, cleared on reboot |
| `/opt/` | optional/third-party software |
| `/proc/` | virtual files representing running processes & kernel info |
| `/dev/` | device files (disks, USB, etc.) |
| `/root/` | home directory of the root (admin) user |

## Explore it
```bash
tree -L 1 /
ls /etc | head
cat /proc/cpuinfo | head -20
cat /proc/meminfo | head -10
```

## Practical example
A misbehaving app? Check `/var/log/syslog` or `/var/log/<appname>/`. A config not loading? Check `/etc/<appname>/`.
