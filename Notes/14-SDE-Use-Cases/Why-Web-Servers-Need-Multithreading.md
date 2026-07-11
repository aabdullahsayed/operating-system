# Why Web Servers Need Multithreading (or Async)

## The problem
A naive web server that handles one request fully before starting the next (single-threaded, synchronous, blocking I/O) can only serve **one client at a time** — every other client waits in line, even though the server is mostly *idle* while waiting for disk/database/network I/O per request.

## Why care?
This is the foundational "why" behind threading, async/await, and event loops — concepts covered in `04-Threads`. Every backend framework (Node.js, ASP.NET Core, Django, Spring) solves this problem, just with different strategies.

## The core insight
Most of a request's time is spent **waiting** (for the database, for a downstream API, for disk I/O) — not computing. A single-threaded blocking server wastes the CPU sitting idle during these waits instead of serving other requests.

## Solution 1: Thread-per-request (traditional, e.g. classic Apache, older Java servers)
Each incoming request gets its own OS thread. While thread A waits on a DB query, thread B can serve a different request concurrently.
- **Pro**: simple mental model, code reads top-to-bottom.
- **Con**: threads are relatively expensive (memory per thread, context-switch overhead) — doesn't scale to tens of thousands of concurrent connections (the "C10K problem").

## Solution 2: Event loop / async I/O (Node.js, modern async frameworks)
A **single thread** runs an event loop; when a request needs I/O, it registers a callback and moves on to handle other requests, only resuming this one when the I/O completes.
- **Pro**: can handle huge numbers of concurrent connections cheaply (no per-connection thread overhead).
- **Con**: a single long CPU-bound operation blocks the *entire* event loop, freezing all other requests — CPU-heavy work must be offloaded (worker threads, separate processes).

## Solution 3: Hybrid (ASP.NET Core, modern Go, Python asyncio)
Use `async/await` for I/O-bound work (frees the thread while waiting) but backed by a **thread pool**, so genuinely CPU-bound work can still run in parallel across cores.

## Real-world takeaway
```
Blocking, single-threaded server:  1 slow DB query blocks ALL other users
Threaded server:                    1 slow DB query blocks 1 thread; others proceed
Async event-loop server:             1 slow DB query blocks nothing; thread handles others meanwhile
```
This is precisely why "async all the way down" became the dominant pattern for I/O-heavy backend services — see `04-Threads/CSharp-Threads.md` for the concrete async/await mechanics.
