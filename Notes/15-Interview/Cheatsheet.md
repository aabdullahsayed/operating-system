# OS Interview Cheat Sheet (Last-Minute Revision)

## Process vs Thread
- Process = isolated memory, expensive. Thread = shared memory, cheap.

## Deadlock — 4 conditions (need ALL 4)
1. Mutual exclusion
2. Hold and wait
3. No preemption
4. Circular wait
→ Break any one to prevent deadlock. Most common fix: **consistent lock ordering**.

## Mutex vs Semaphore
- Mutex = 1 owner, binary lock.
- Semaphore = N slots, no ownership.

## Scheduling algorithms
- FCFS: simple, convoy effect.
- SJF: optimal avg wait, needs to know burst time, can starve.
- Round Robin: fair, good for interactive systems, more context switches.
- Priority + Aging: prevents starvation of low-priority processes.

## Memory
- Stack: fast, auto-freed, function-scoped, can overflow (deep recursion).
- Heap: manual/GC-managed, RAM-limited, can leak.
- Virtual memory: isolation + running programs bigger than RAM.
- Page fault: minor (cheap, remap) vs major (expensive, disk read).

## TCP vs UDP
- TCP: reliable, ordered, connection (handshake), slower. → web, DB.
- UDP: unreliable, connectionless, faster. → DNS, video calls, gaming.

## fork() vs exec()
- `fork()`: creates a new process (copy of caller). Returns twice.
- `exec()`: replaces current process's code — same PID, new program. Doesn't create a new process.

## Signals
- SIGTERM (15): polite request to stop, catchable.
- SIGKILL (9): forced, uncatchable.
- SIGINT (2): Ctrl+C.

## Key debugging tools → what they answer
| Tool | Answers |
|---|---|
| `strace` | What syscalls is this process making? |
| `lsof` | What files/sockets does this process have open? |
| `gdb` | Why did this compiled program crash (backtrace)? |
| `journalctl -u <service>` | Why won't this systemd service start? |
| `dmesg` | Was this process OOM-killed? Any hardware/disk errors? |
| `top`/`htop` | CPU/memory usage per process, live |
| `iostat`/`iotop` | Disk I/O bottlenecks |
| `ss`/`netstat` | What's listening/connected on which ports? |

## Golden one-liners for interviews
- "Race condition = unsynchronized access to shared mutable state."
- "Deadlock prevention = break one of the 4 Coffman conditions, usually via consistent lock ordering."
- "Virtual memory gives isolation and lets programs exceed physical RAM via paging."
- "Async/await frees a thread during I/O waits instead of blocking it — key to high-concurrency servers."
- "Containers = namespaces (isolation) + cgroups (resource limits), sharing the host kernel — lighter than VMs."
