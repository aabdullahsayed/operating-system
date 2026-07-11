# dmesg

## What is it?
`dmesg` prints the **kernel ring buffer** — low-level messages from the Linux kernel itself: hardware events, driver messages, and critically, **OOM killer** activity and hardware/filesystem errors.

## Why care?
When something is killed mysteriously (no error in your app logs, it just... stops), or hardware/disk issues are suspected, `dmesg` is the place application-level logs can't see into.

## Common usage
```bash
dmesg                       # print entire kernel log buffer
dmesg | tail -50               # last 50 kernel messages
dmesg -T                         # human-readable timestamps (instead of raw seconds since boot)
dmesg -w                           # watch/follow live, like `tail -f`
dmesg --level=err,warn                # only errors and warnings
```

## Finding OOM (Out-Of-Memory) kills — the #1 real-world use case
```bash
dmesg -T | grep -i "killed process"
```
Output looks like:
```
[Tue Jul 11 10:15:22 2026] Out of memory: Killed process 1234 (node) total-vm:2048000kB, anon-rss:1998000kB
```
This confirms: your process was killed by the kernel's **OOM Killer** because the system ran out of memory — not a crash in your code, but the OS forcibly terminating it to protect overall system stability. Solution: investigate memory usage/leaks, or increase available memory/limits.

## Finding disk errors
```bash
dmesg | grep -i "error\|fail" | grep -i "sda\|disk"
```

## Practical example
A container mysteriously restarts under load with no application error logged? Check the **host's** `dmesg` (not the container's logs) — if you see "Killed process" for that container's process, it's OOM, and you need to either fix a memory leak or raise the container's memory limit.
