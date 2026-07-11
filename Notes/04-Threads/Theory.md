# Threads — Theory

## What is it?
A **thread** is the smallest unit of execution within a process. A process can have multiple threads that **share the same memory space** (heap, global data) but each has its own stack and register set.

## Why care?
Modern apps are multithreaded by default: web servers handle many requests concurrently, UI apps keep the interface responsive while doing work in the background, and understanding threads is essential to avoid race conditions and deadlocks — common interview and production topics.

## Process vs Thread
| | Process | Thread |
|---|---|---|
| Memory | Isolated (own address space) | Shared (within same process) |
| Creation cost | Expensive | Cheap |
| Communication | IPC needed (pipes, sockets) | Direct (shared variables) |
| Crash impact | One process crashing doesn't affect others | One thread crashing can take down the whole process |

## Why use threads?
1. **Concurrency** — handle many tasks seemingly at once (e.g., serve multiple clients).
2. **Parallelism** — actually run simultaneously on multiple CPU cores for speed.
3. **Responsiveness** — keep an app UI responsive while background work happens.

## The catch: shared memory = shared danger
Because threads share memory, two threads writing to the same variable at the same time causes a **race condition** — unpredictable, hard-to-reproduce bugs. This is why `06-Synchronization` (mutex, semaphore) exists.

## Thread lifecycle
```
NEW → RUNNABLE → RUNNING → (BLOCKED/WAITING) → TERMINATED
```
Same states as a process, but multiple threads share one process's resources.
