# Interview Questions — OS Fundamentals

Quick-fire theory questions with concise model answers. Cover the "why," not just the definition.

## Process & Threads
**Q: What's the difference between a process and a thread?**
A: A process is an isolated, independent execution unit with its own memory space; a thread is a unit of execution *within* a process that shares memory with other threads in the same process. Threads are cheaper to create and communicate directly via shared memory; processes are isolated (fault-tolerant) but more expensive and need IPC to communicate.

**Q: What happens when you call `fork()`?**
A: The OS creates a near-exact copy of the calling process (new PID, copy-on-write memory). `fork()` returns twice: 0 in the child, the child's PID in the parent.

**Q: What is a zombie process?**
A: A process that has terminated but whose exit status hasn't been read by its parent (via `wait()`) yet — it stays in the process table as a "zombie" (state Z) until reaped.

## Concurrency
**Q: What is a race condition? Give an example.**
A: When two threads access shared data concurrently and the outcome depends on unpredictable timing — e.g., two threads both reading `counter=0`, both incrementing, both writing `1` instead of the expected `2`.

**Q: Mutex vs Semaphore?**
A: A mutex allows only 1 thread at a time and has ownership (only the locking thread can unlock). A semaphore allows N concurrent threads and has no ownership concept — any thread can signal/release.

**Q: What are the 4 necessary conditions for deadlock?**
A: Mutual exclusion, hold-and-wait, no preemption, circular wait. Breaking any one prevents deadlock.

**Q: How would you prevent deadlock in a bank transfer system?**
A: Always acquire account locks in a consistent global order (e.g., sorted by account ID), regardless of transfer direction — this breaks the circular wait condition.

## Memory
**Q: Stack vs Heap?**
A: Stack: fast, automatic, fixed-size, function-scoped (local vars, call frames). Heap: slower, manually managed or garbage-collected, size limited by RAM, persists until explicitly freed/collected.

**Q: What is virtual memory and why does it exist?**
A: An abstraction giving each process its own private, contiguous address space, translated to physical RAM by the MMU. Exists for isolation/security (processes can't see each other's memory) and to allow running programs larger than physical RAM.

**Q: What's a page fault?**
A: When a process accesses a virtual memory page not currently mapped to physical RAM — a minor fault just updates a mapping (cheap), a major fault requires loading from disk (expensive).

## Scheduling
**Q: Compare FCFS, SJF, and Round Robin.**
A: FCFS is simple but can cause a long job to block short ones (convoy effect). SJF minimizes average wait time but needs to know job length upfront and can starve long jobs. Round Robin gives every process a fair time slice, good for interactive/responsive systems, at the cost of more context switches.

## Storage
**Q: What is an inode?**
A: A data structure storing a file's metadata (permissions, size, timestamps, pointers to data blocks) — separate from the filename, which lives in a directory entry.

**Q: Hard link vs symlink?**
A: A hard link is another directory entry pointing to the same inode (data survives as long as any hard link exists). A symlink is a separate file containing a path string pointing to another file (breaks if the target moves/is deleted).

## Networking
**Q: TCP vs UDP — when would you use each?**
A: TCP is connection-oriented and reliable (guaranteed delivery/order) — use for correctness-critical traffic (HTTP, databases). UDP is connectionless and unreliable but fast — use where speed matters more than occasional loss (DNS, video/voice calls, gaming).

See `Scenarios.md` for deeper, discussion-style questions and `Coding.md` for hands-on problems.
