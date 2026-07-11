# CPU Scheduling — Visual Examples

## Setup
Assume 3 processes arrive at time 0:
| Process | Burst Time (needed CPU time) |
|---|---|
| P1 | 5 |
| P2 | 3 |
| P3 | 8 |

## FCFS (First Come First Served)
Runs in order: P1, then P2, then P3.
```
P1 [0-5] P2 [5-8] P3 [8-16]
```
- P1 waits 0, P2 waits 5, P3 waits 8 → **Avg wait = (0+5+8)/3 = 4.33**

## SJF (Shortest Job First)
Runs shortest first: P2(3), P1(5), P3(8).
```
P2 [0-3] P1 [3-8] P3 [8-16]
```
- P2 waits 0, P1 waits 3, P3 waits 8 → **Avg wait = (0+3+8)/3 = 3.67** (better than FCFS!)

## Round Robin (quantum = 2)
```
P1[0-2] P2[2-4] P3[4-6] P1[6-8] P2[8-9](done) P3[9-11] P1[11-12](done) P3[12-15](done)
```
Each process gets a turn of 2 time units before cycling to the next — more context switches, but nobody waits too long before getting *some* CPU time (good for responsiveness).

## Takeaway
- **FCFS**: simple, but a long job blocks everything behind it (bad for interactive systems).
- **SJF**: optimal average wait time, but requires knowing job length in advance (rarely realistic) and can starve long jobs.
- **Round Robin**: best for interactive/responsive systems (like your desktop OS or a web server) — this is closest to what real OSes actually do.

## Drawing it yourself
Try drawing a Gantt chart (timeline blocks like above) for 4 processes with burst times `6, 2, 4, 1` under FCFS vs SJF vs Round Robin (quantum=2) — compare average wait times.
