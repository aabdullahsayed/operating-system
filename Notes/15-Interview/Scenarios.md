# Interview Scenario Questions (System Design + OS)

Open-ended, discussion-style questions common in senior/system-design-adjacent interviews.

## Scenario 1: "Our API server's memory keeps growing until it crashes."
**What to discuss**:
- Distinguish a real memory leak (unreachable-but-referenced objects growing, e.g. a static cache never evicted) vs normal GC behavior (garbage collectors don't always shrink heap immediately).
- Tools: heap snapshots (`08-Memory/Garbage-Collection.md`), `dmesg` to confirm OOM kills, RSS tracking over time (`13-Performance/Memory-Usage.md`).
- Mitigation: fix the leak (eviction policy on caches), add memory limits + alerting, consider restarting on a schedule as a stopgap (not a real fix).

## Scenario 2: "Requests are randomly hanging for 30+ seconds under load."
**What to discuss**:
- Could be thread pool exhaustion (all worker threads blocked on slow I/O — see `14-SDE-Use-Cases/ASPNET-Core-and-OS.md`).
- Could be a deadlock on a shared resource (DB row lock contention, or an application-level lock — `07-Deadlocks`).
- Could be disk I/O bottleneck (`13-Performance/Disk-Usage.md` — check `iostat`).
- Diagnosis tools: thread dumps (`jstack`, or language equivalent), `strace`/`gdb` for stuck processes, DB's own deadlock detection logs.

## Scenario 3: "Design a system that handles 100,000 concurrent connections on limited hardware."
**What to discuss**:
- Thread-per-connection won't scale (memory/context-switch overhead) — need an event-driven, non-blocking I/O model (`epoll`) — see `Why-Nginx-Is-Event-Driven.md`.
- Consider a reverse proxy (Nginx) in front of application servers.
- Discuss connection pooling to backend databases (limited concurrent DB connections via semaphores).

## Scenario 4: "Two microservices occasionally deadlock waiting on each other."
**What to discuss**:
- This is a distributed-systems version of the Dining Philosophers problem — circular wait across service boundaries.
- Mitigations: timeouts on all inter-service calls (breaks "no preemption" — if a call times out, retry/fail instead of waiting forever), avoiding synchronous circular call chains in the architecture, circuit breakers.

## Scenario 5: "How would you debug a container that keeps restarting with no error in application logs?"
**What to discuss**:
- Check the **host's** `dmesg` for OOM kills (container logs won't show this — the kernel force-killed the process).
- Check container resource limits (`docker inspect`) vs actual usage — likely hitting a memory limit.
- Consider `strace`/`journalctl` if application-level logs are insufficient.

## How to approach these in an interview
1. Ask clarifying questions (what does "slow" mean — throughput, latency, specific endpoint?).
2. State your hypothesis and how you'd confirm/deny it with a specific tool.
3. Propose both an immediate mitigation and a root-cause fix.
4. Mention trade-offs — there's rarely one "correct" answer; show you understand the trade-offs of each approach.
