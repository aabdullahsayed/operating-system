# CPU Usage Analysis

## What is it?
Measuring how much CPU time processes/threads are consuming, and identifying whether your app is **CPU-bound** (bottlenecked by computation) vs **I/O-bound** (bottlenecked by waiting on disk/network).

## Why care?
"Why is my server slow?" is one of the most common production questions — and the first branch in diagnosing it is: is the CPU actually busy, or is it waiting on something else?

## Quick checks
```bash
top                    # live view; check "%CPU" per process, and overall load average
htop                     # nicer visual version, per-core breakdown
mpstat 1                   # per-core CPU stats, updated every 1 second
```

## Understanding "load average"
```bash
uptime
# load average: 2.15, 1.80, 1.45   (1 min, 5 min, 15 min averages)
```
Load average roughly = average number of processes wanting CPU time (running + waiting). **Compare it to your CPU core count**: load average of 4 on a 4-core machine ≈ fully utilized; load average of 8 on a 4-core machine means processes are queuing up, waiting for CPU.
```bash
nproc         # how many CPU cores you have
```

## CPU-bound vs I/O-bound
| Symptom | Likely cause |
|---|---|
| `%CPU` near 100%, load average high | CPU-bound — need faster algorithm, more cores, or caching |
| `%CPU` low, but requests still slow | I/O-bound — waiting on disk/network/DB; check `iostat`, DB query times |
| High `%CPU` in "user" time | Your application code is doing heavy computation |
| High `%CPU` in "system"/"kernel" time | Heavy syscall usage (lots of I/O calls, context switching) |

```bash
top   # press '1' to see per-core breakdown; look at "us" (user) vs "sy" (system) columns
```

## Profiling which code is hot (not just which process)
```bash
# Python
python3 -m cProfile -s cumulative myscript.py

# Node.js
node --prof app.js && node --prof-process isolate-*.log

# Java
async-profiler / jstack for thread dumps
```

## Practical example
An API endpoint is slow. `top` shows the process at 5% CPU, not high — that rules out CPU-bound causes; the bottleneck is elsewhere (likely a slow DB query or external API call) — check `13-Performance/Profiling.md` and network/DB timing instead.
