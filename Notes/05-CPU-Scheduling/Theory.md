# CPU Scheduling — Theory

## What is it?
When there are more processes/threads ready to run than CPU cores available, the OS **scheduler** decides which one runs next, and for how long.

## Why care?
Explains why your background job feels slow when the CPU is busy, why some processes get priority (`nice` values), and it's a very common interview theory topic.

## Key metrics schedulers optimize for
- **Throughput** — how many processes complete per unit time
- **Turnaround time** — total time from submission to completion
- **Waiting time** — time spent in the ready queue (not running)
- **Response time** — time from request until first response (important for interactive apps)
- **Fairness** — no process starves indefinitely

## Common algorithms
| Algorithm | How it works | Trade-off |
|---|---|---|
| **FCFS** (First Come First Served) | Run in arrival order | Simple but causes "convoy effect" (short jobs stuck behind long ones) |
| **SJF** (Shortest Job First) | Run shortest job next | Minimizes avg wait time, but needs to predict job length; can starve long jobs |
| **Round Robin** | Each process gets a fixed time slice ("quantum"), then goes to back of queue | Fair, good for interactive systems; too-small quantum wastes time on context switches |
| **Priority Scheduling** | Higher priority runs first | Can starve low-priority processes (fixed with "aging" — gradually raising priority the longer a process waits) |
| **Multilevel Feedback Queue** | Multiple queues with different priorities/quantum, processes move between them based on behavior | Used by real OSes (Linux's CFS is inspired by similar ideas) — adapts to whether a process is CPU-bound or I/O-bound |

## Linux's actual scheduler: CFS (Completely Fair Scheduler)
Linux uses **CFS**, which tries to give every runnable process a "fair share" of CPU time, tracked via a red-black tree ordered by "virtual runtime" (how much CPU time a process has already had). Processes with less virtual runtime get scheduled next.

## nice values (priority hints)
```bash
nice -n 10 mycommand      # lower priority (range -20 to 19; higher = "nicer" = lower priority)
renice -n 5 -p 1234        # change priority of running process 1234
```
Only root can set negative (higher priority) nice values.

## Context switching cost
Switching between processes/threads isn't free — the CPU must save/restore registers, memory mappings, etc. Too many context switches (e.g. too many threads competing) can hurt performance more than help — this is why threadpools have limits.
