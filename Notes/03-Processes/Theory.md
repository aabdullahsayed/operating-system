# Processes — Theory

## What is it?
A **process** is a running instance of a program — it has its own memory space, its own set of open files, and a unique **PID** (Process ID).

## Why care?
Every program you run — your app server, your browser, your database — is a process. Understanding processes explains crashes, zombie processes, memory leaks, and how your code actually executes.

## Process vs Program
- **Program** = static file on disk (e.g. `node`, `python3`, your compiled binary)
- **Process** = that program *loaded into memory and running*

You can run the same program many times → many processes, same code, different memory/PID.

## What's inside a process (memory layout)
```
High addresses
┌─────────────┐
│   Stack     │  ← function calls, local variables (grows down)
├─────────────┤
│      ↓      │
│   (free)    │
│      ↑      │
├─────────────┤
│   Heap      │  ← dynamic memory (malloc/new) (grows up)
├─────────────┤
│   Data      │  ← global/static variables
├─────────────┤
│   Text/Code │  ← the compiled instructions
└─────────────┘
Low addresses
```

## Process states
```
NEW → READY → RUNNING → (WAITING) → TERMINATED
                 ↑___________|
```
- **Ready**: waiting for CPU time
- **Running**: actively executing on a CPU core
- **Waiting/Blocked**: waiting on I/O (disk, network) or a lock
- **Terminated**: finished, waiting for parent to read its exit status (else it's a "zombie")

## Parent-child relationship
Every process (except the first, `init`/`systemd`, PID 1) has a **parent**. In Linux, `fork()` creates a child copy of the calling process; `exec()` replaces a process's code with a new program.

See `C-Process-Example.md` for hands-on code.
