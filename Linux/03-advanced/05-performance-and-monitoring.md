# 3.5 — Performance and Monitoring

## CPU

```bash
$ top                     # live process/CPU view
$ htop                      # nicer, colorized, scrollable
$ mpstat 1 5                  # per-CPU stats, 5 samples 1 second apart
$ uptime                        # load average over 1/5/15 minutes
```

Load average interpretation: on a 4-core machine, a load of `4.00`
means the CPUs are fully utilized with no queueing; `8.00` means tasks
are waiting roughly 2x longer than they need to.

## Memory

```bash
$ free -h                  # total/used/free RAM and swap, human-readable
$ vmstat 1 5                 # memory, swap, IO, CPU stats over time
$ ps aux --sort=-%mem | head -10   # top 10 memory-hungry processes
```

Key `free -h` columns: `available` (what's actually usable by new
processes, accounting for reclaimable cache) matters more than `free`
(literally unused) — Linux aggressively uses "free" RAM for disk cache.

## Disk I/O

```bash
$ iostat -x 1 5           # detailed disk I/O stats over time
$ iotop                     # like top, but for disk I/O per process
$ df -h                       # disk space usage
$ du -sh /var/* | sort -rh      # biggest space users, sorted
```

## Network

```bash
$ iftop                  # live bandwidth usage per connection
$ nload                    # simple in/out bandwidth graph
$ ss -s                      # socket statistics summary
```

## Finding what's slow: a systematic approach

```bash
$ uptime                          # 1. Is the system under load at all?
$ top                               # 2. Is it CPU-bound? Which process?
$ free -h                             # 3. Is it memory-bound? Swapping?
$ iostat -x 1 5                         # 4. Is it disk I/O-bound?
$ ss -tulpn                               # 5. Is it network-bound / blocked on a port?
```

## Log-based performance investigation

```bash
$ journalctl -u myapp --since "10 min ago" | grep -i "slow\|timeout\|error"
$ awk '{print $NF}' access.log | sort -n | tail -20     # slowest 20 response times, if logged
```

## Benchmarking tools

```bash
$ ab -n 1000 -c 10 http://localhost/           # Apache Bench: 1000 requests, 10 concurrent
$ time curl -s http://localhost/ > /dev/null      # time a single request
$ stress-ng --cpu 4 --timeout 30s                    # artificially load-test CPU
```

## Setting resource limits

```bash
$ ulimit -a                 # show current limits for this shell
$ ulimit -n 4096              # raise max open file descriptors for this session
```

Persistent limits go in `/etc/security/limits.conf`:
```
myuser  soft  nofile  4096
myuser  hard  nofile  8192
```

## Try It Yourself

- [ ] Run `uptime` and interpret the load average against your CPU count (`nproc`)
- [ ] Run `free -h` and identify used vs available memory
- [ ] Run `ps aux --sort=-%mem | head -10` and identify the top memory consumer
- [ ] Install and run `iotop` (needs sudo) to watch disk I/O live
- [ ] Use `time curl -s https://example.com > /dev/null` to measure request latency

## Quiz

**Q1. On a 4-core machine, is a load average of 3.5 concerning?**

<details>
<summary>Show answer</summary>
Not particularly — a load average up to roughly the number of cores (4
here) generally means the CPUs are busy but not queueing significant
extra work. Concern grows once load average significantly exceeds core
count, indicating processes are waiting for CPU time.
</details>

**Q2. Why does `free -h` show a small "free" number even on an idle system, and why isn't that a problem?**

<details>
<summary>Show answer</summary>
Linux uses otherwise-idle RAM as disk cache to speed up file access.
That memory shows as "used" but is instantly reclaimable when an
application needs it — the "available" column reflects this and is the
more meaningful number to watch.
</details>

**Q3. What's the difference between `iostat` and `iotop`?**

<details>
<summary>Show answer</summary>
`iostat` reports aggregate disk I/O statistics per device over time.
`iotop` breaks I/O down per-process, live, like `top` does for CPU —
useful for finding *which* process is responsible for heavy disk usage.
</details>

---
Next: `06-automation-and-cron.md`
