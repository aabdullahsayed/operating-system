# Hands-On Labs

Beyond this repo's own `Practice.md` files, here are deeper hands-on projects to solidify OS understanding.

## 1. Build a tiny shell
Write a C program that reads a command, `fork()`s, `exec()`s it, and `wait()`s — then add support for `|` (pipes) and `&` (background jobs). This single project touches `03-Processes`, `06-Synchronization` (if you add job control), and `11-System-Programming` almost entirely.

## 2. Implement your own thread pool
In your language of choice, implement a thread pool from scratch (a fixed number of worker threads pulling tasks from a shared queue) without using the language's built-in thread pool. Forces you to correctly apply mutexes/condition variables from `06-Synchronization`.

## 3. Build a simple key-value store with a TCP server
Combine `10-Networking-and-OS` (sockets) with `06-Synchronization` (protecting the shared data structure from concurrent client requests) to build a minimal Redis-like server: `SET key value`, `GET key`, over raw TCP sockets.

## 4. Reproduce and fix a deadlock
Deliberately write code with a deadlock (two locks, opposite order), confirm it hangs, then fix it three different ways (lock ordering, timeout, single global lock) and discuss trade-offs of each.

## 5. Build a load tester
Write a script that fires N concurrent HTTP requests at a server and reports throughput + p50/p99 latency — reinforces `13-Performance/Benchmark.md` concepts hands-on rather than just using `ab`/`wrk`.

## 6. xv6 (MIT's teaching OS) — for the ambitious
Build and modify xv6, a minimal Unix-like teaching operating system used in MIT's 6.S081 course — an excellent (though advanced) way to see process scheduling, memory management, and file systems implemented from scratch in real, readable code.
https://pdos.csail.mit.edu/6.828/2023/xv6.html

## 7. Recreate a mini Docker (namespaces from scratch)
Using `unshare` and `chroot` on Linux, manually create a minimal isolated environment for a process — demystifies exactly what `How-Docker-Uses-Namespaces.md` describes, hands-on.
```bash
sudo unshare --pid --fork --mount-proc bash   # new PID namespace, try running `ps aux` inside
```
