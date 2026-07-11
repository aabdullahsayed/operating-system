# Why Nginx Is Event-Driven

## The problem
Nginx needed to handle tens of thousands of concurrent connections efficiently — the older Apache "process/thread per connection" model (prefork/worker MPM) hits scaling limits because each connection's thread/process consumes memory and CPU context-switch overhead even while idle (just waiting for data).

## Why care?
This connects directly to `Why-Web-Servers-Need-Multithreading.md` and shows the event-driven alternative in a widely-deployed, battle-tested system.

## Nginx's architecture: a small number of worker processes, each event-driven
Nginx typically runs **one worker process per CPU core** (not per connection!). Each worker uses an event loop (built on `epoll` on Linux) to handle **thousands of connections simultaneously** using **non-blocking I/O** — no thread-per-connection at all.

```
Traditional (Apache prefork): 10,000 connections → 10,000 processes/threads
Nginx (event-driven):          10,000 connections → handled by ~4-8 worker processes total
```

## How `epoll` makes this possible
`epoll` is a Linux kernel mechanism that lets a single thread efficiently monitor **thousands of file descriptors (sockets)** and get notified only when one has data ready — instead of the old, wasteful approach of checking each socket one by one (`select`/`poll`, which scale poorly with connection count).

```
Without epoll: "check socket 1... check socket 2... check socket 3..." (wasteful, O(n) per check)
With epoll:    "kernel, tell me WHEN any of these 10,000 sockets has data" (efficient, event-driven)
```

## Why this matters for memory/CPU efficiency
Each Apache-style thread/process needs its own stack (megabytes of memory) even while completely idle. Nginx's event loop model uses a small, fixed number of OS threads regardless of connection count — dramatically lower memory footprint at high concurrency, which is exactly why Nginx became the go-to reverse proxy/load balancer for high-traffic sites.

## The trade-off
Event-driven code is harder to write and reason about (callback-based or async flow, vs simple sequential "one thread per connection" logic) — this is the same fundamental trade-off discussed in `Why-Web-Servers-Need-Multithreading.md` for Node.js.

## Practical example
This is why a single Nginx instance can comfortably reverse-proxy tens of thousands of concurrent client connections to a small pool of backend application servers, while acting as a lightweight, highly efficient traffic director.
