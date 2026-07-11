# Memory Usage Analysis

## What is it?
Measuring how much RAM processes are using, spotting leaks, and understanding the difference between virtual size and actual physical memory consumed.

## Why care?
Memory leaks and OOM kills are among the most common production incidents — proactive monitoring here prevents 3am pages.

## Key commands
```bash
free -h                          # overall system memory
ps aux --sort=-%mem | head -10     # top 10 memory-hungry processes
top                                  # press 'M' to sort by memory
cat /proc/<pid>/status | grep Vm       # detailed memory breakdown for one process
```

## Understanding process memory metrics
```bash
ps -o pid,vsz,rss,comm -p <pid>
```
- **VSZ** (Virtual Size): total virtual address space reserved — often much larger than actual usage, includes memory-mapped files, unused reserved space. **Not a reliable "how much RAM is this using" number.**
- **RSS** (Resident Set Size): actual physical RAM currently used by this process. **This is the number that matters** for "how much RAM is this actually consuming."

## Spotting a memory leak
Watch RSS over time — a healthy process's memory should stabilize (with normal fluctuation); a leak shows **steady, continuous growth** with no plateau.
```bash
while true; do
  ps -o rss= -p <pid>
  sleep 60
done
```
Or better, use a proper monitoring tool (Prometheus + Grafana) to graph RSS over hours/days — leaks are obvious as a steadily climbing line.

## Language-specific memory profiling
```bash
# Python
pip install memory_profiler --break-system-packages
python3 -m memory_profiler myscript.py

# Node.js
node --inspect app.js   # then use Chrome DevTools > Memory tab > heap snapshot

# Java
jmap -heap <pid>
jcmd <pid> GC.heap_info
```

## Practical example
A Node.js API's RSS climbs from 200MB to 2GB over 3 days, then gets OOM-killed. Take heap snapshots at hour 1 and hour 24 via Chrome DevTools, compare "retained size" per object type — the object type growing unbounded points directly to the leak's source (often an ever-growing cache, array, or unremoved event listener).
