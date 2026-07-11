# RAM Basics

## What is it?
RAM (Random Access Memory) is the computer's fast, volatile working memory — where running programs and their data live while executing (as opposed to disk, which is slow but permanent).

## Why care?
"Out of memory" crashes, slow apps due to swapping, and memory leaks are everyday SDE problems. Understanding RAM basics is the foundation for all of `08-Memory`.

## Key facts
- **Volatile**: contents are lost when power is cut (unlike disk/SSD).
- **Fast**: orders of magnitude faster than disk access (nanoseconds vs milliseconds).
- **Limited**: much smaller capacity than disk, and shared across all running programs.

## Checking memory on Linux
```bash
free -h                  # human-readable memory summary
cat /proc/meminfo | head  # detailed breakdown
htop                      # visual, live memory usage per process
```

## Understanding `free -h` output
```
              total        used        free      shared  buff/cache   available
Mem:           16Gi       4.2Gi       2.1Gi       200Mi        10Gi        11Gi
```
- **used**: actively used by processes
- **free**: completely unused
- **buff/cache**: memory Linux is using to cache disk data for speed — this is *reclaimable*, not wasted! Linux aggressively uses "free" RAM for caching, so `available` is the more meaningful "how much can I actually use" number.

## Swap (virtual memory backup)
When RAM is full, the OS can move inactive pages to disk ("swap") to free RAM for active processes. Swapping is **slow** (disk speed) — heavy swap usage is a major performance red flag.
```bash
free -h        # look at the "Swap" row
swapon --show   # list swap devices
```

## Practical example
Your app randomly gets killed in production? Check `dmesg | grep -i "killed process"` — likely the **OOM Killer** (Out-Of-Memory killer) terminated it because the system ran out of RAM.
