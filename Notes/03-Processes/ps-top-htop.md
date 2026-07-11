# ps, top, htop

## What is it?
Tools to **see what processes are running** on your machine right now — CPU/memory usage, PID, status.

## Why care?
"Why is my server slow?" "Is my app still running?" "Which process is eating all my RAM?" — these tools answer that in seconds. Essential for debugging production issues.

## `ps` — snapshot of processes
```bash
ps aux                    # all processes, all users, detailed
ps aux | grep node         # find a specific process by name
ps -ef                     # alternative format, shows parent PID (PPID)
```
Key columns in `ps aux`: `PID`, `%CPU`, `%MEM`, `STAT` (process state), `COMMAND`.

## `top` — live, auto-refreshing view
```bash
top
```
- Press `M` to sort by memory usage
- Press `P` to sort by CPU usage
- Press `k` then type a PID to kill a process
- Press `q` to quit

## `htop` — the nicer, colorful version (install: `sudo apt install htop`)
```bash
htop
```
- Arrow keys to select a process
- `F9` to kill, `F6` to sort by column
- Shows per-core CPU bars — great for spotting a single-threaded bottleneck

## Practical example
Your Node server feels frozen:
```bash
ps aux | grep node
# note the PID, check %CPU — is it stuck at 100%? Likely an infinite loop.
```
