# Deadlocks — Theory

## What is it?
A **deadlock** is a state where two or more threads/processes are each waiting for a resource held by the other — none can proceed, forever.

## Why care?
Deadlocks freeze production systems silently (no crash, no error — just hung requests). Diagnosing and preventing them is a core skill, and it's a top interview topic.

## The 4 necessary conditions (Coffman conditions)
A deadlock can only happen if **all 4** are true simultaneously:
1. **Mutual Exclusion** — resources can't be shared (only one thread can hold a lock at a time).
2. **Hold and Wait** — a thread holds a resource while waiting for another.
3. **No Preemption** — a resource can't be forcibly taken away; it must be released voluntarily.
4. **Circular Wait** — a cycle exists: A waits for B, B waits for C, C waits for A.

**Break any one of these 4 conditions and deadlock becomes impossible.** This is the basis of all prevention strategies.

## Simple example
```
Thread A: locks Resource 1, then tries to lock Resource 2
Thread B: locks Resource 2, then tries to lock Resource 1
```
Both wait forever → deadlock.

## Deadlock vs Starvation vs Livelock
| | Deadlock | Starvation | Livelock |
|---|---|---|---|
| Threads are... | blocked, waiting forever | technically running but never getting the resource they need (e.g. always outranked by higher priority) | actively changing state but making no real progress (e.g. two people stepping side to side to avoid each other in a hallway, forever) |

## How to prevent deadlock (attack the 4 conditions)
1. **Break circular wait**: always acquire locks in the same global order (see `Dining-Philosophers.md`).
2. **Break hold-and-wait**: acquire all needed locks at once, or release held locks if you can't get the next one.
3. **Allow preemption**: use timeouts on lock attempts (`tryLock(timeout)`), and back off/retry if it fails.
4. **Break mutual exclusion**: not always possible (some resources genuinely can't be shared), but consider lock-free / immutable data structures where possible.

## Detection vs Prevention vs Avoidance
- **Prevention**: design the system so deadlock structurally cannot occur (most practical, most common in real code).
- **Avoidance**: dynamically check before granting a resource whether it could lead to deadlock (e.g., Banker's Algorithm — theoretical, rarely used in practice due to overhead).
- **Detection**: let deadlocks happen, but periodically scan for cycles in the "waits-for" graph and kill/rollback one of the involved processes (used in databases).
