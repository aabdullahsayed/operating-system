# Disk Usage Analysis

## What is it?
Measuring how much disk space is used/free, finding what's consuming it, and monitoring disk I/O throughput/latency.

## Why care?
"Disk full" crashes services in ugly ways (databases refusing writes, logs failing silently). Disk I/O bottlenecks are also a common, often-overlooked performance issue.

## Space usage
```bash
df -h                         # free space per mounted filesystem
df -i                           # free INODES per filesystem (see 09-Storage/Inode.md)
du -sh /var/log                   # total size of a directory
du -sh /var/log/* | sort -rh | head -10    # biggest subdirectories/files, sorted
ncdu /                               # interactive visual disk usage explorer (install: apt install ncdu)
```

## Finding what's eating your disk (the fast way)
```bash
du -ah / 2>/dev/null | sort -rh | head -20
```
This lists the 20 largest files/directories system-wide — usually finds the culprit (huge log file, forgotten backup, Docker image bloat) in seconds.

## Common culprits
- **Log files that never rotate**: `/var/log/*.log` growing unbounded — fix with `logrotate`.
- **Docker**: unused images/containers/volumes pile up — `docker system df` then `docker system prune`.
- **Core dumps**: crash dumps from `ulimit -c unlimited` can be huge — `find / -name "core*" -size +100M`.

## Monitoring disk I/O (throughput and latency, not just space)
```bash
iostat -x 1              # extended stats, refreshed every 1 second
iotop                       # like `top` but for disk I/O per process (needs sudo)
```
Key columns in `iostat -x`: `%util` (how busy the disk is), `await` (average wait time per I/O request — high values indicate a bottleneck).

## Practical example
A database server feels sluggish. `top` shows low CPU usage, but `iostat -x 1` shows `%util` near 100% and high `await` — the disk itself is the bottleneck (too many random reads/writes for the storage's IOPS capacity), not the application code.
