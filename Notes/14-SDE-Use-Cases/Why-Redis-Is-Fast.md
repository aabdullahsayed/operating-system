# Why Redis Is Fast

## The claim
Redis can handle 100,000+ operations per second on a single core, with sub-millisecond latency — understanding *why* connects directly to OS concepts you've already learned.

## Why care?
This is a great "everything connects" case study — Redis's speed comes from deliberate architectural choices exploiting exactly the OS concepts in this repo.

## Reason 1: Everything lives in RAM (see `08-Memory/RAM.md`)
Redis is primarily an in-memory data store — no disk seeks on the read/write hot path (unlike traditional databases that must read from disk for uncached data). RAM access is orders of magnitude faster than disk, even SSD.

## Reason 2: Single-threaded event loop (avoids synchronization overhead)
Redis's core command processing is **single-threaded** — this sounds like a limitation, but it means **no locks, no mutexes, no race conditions** (see `06-Synchronization`) on its data structures, because only one thread ever touches them. This eliminates an entire category of overhead and complexity that a multi-threaded design would require.

Redis handles concurrency via an **event loop** (similar to Node.js — see `Why-Nginx-Is-Event-Driven.md`) using non-blocking I/O (`epoll` on Linux) to serve many client connections from that single thread, switching between them whenever one is waiting on network I/O rather than blocking.

## Reason 3: Efficient data structures
Redis uses purpose-built, memory-efficient data structures (skip lists for sorted sets, hash tables for regular keys, etc.) designed for O(1) or O(log n) operations — algorithmic efficiency compounds with the low-level speed above.

## Reason 4: Simple, binary-safe protocol (RESP)
Redis's wire protocol is lightweight to parse — minimal CPU spent on protocol overhead compared to more verbose protocols (like older HTTP/XML-based ones).

## The trade-off (nothing is free)
- Single-threaded processing means a single slow/expensive command (e.g. `KEYS *` on a huge dataset) blocks *all* other clients momentarily — this is a direct, real consequence of the single-threaded design.
- Being RAM-based means data is limited by available memory and (without persistence configured) vulnerable to loss on crash — Redis offers optional persistence (RDB snapshots, AOF logs) as a trade-off between durability and speed.

## Practical example
This is exactly why Redis documentation warns against running `KEYS *` (an O(n) blocking scan) on a large production dataset — it blocks the single event-loop thread from serving any other client until it completes, causing a latency spike for every connected client simultaneously.
