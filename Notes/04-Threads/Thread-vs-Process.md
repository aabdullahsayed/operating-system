# Thread vs Process — Interview Cheat Sheet

## Core difference (one-liner)
**Processes are isolated; threads share memory within a process.**

## Comparison Table
| Aspect | Process | Thread |
|---|---|---|
| Memory space | Own, isolated | Shared with sibling threads |
| Creation overhead | High (OS allocates new memory space) | Low (reuses process memory) |
| Context switch cost | Higher | Lower |
| Communication | IPC (pipes, sockets, shared memory) | Direct via shared variables |
| Fault isolation | One process crashing doesn't affect others | One thread crashing can crash entire process |
| Example | Chrome tabs each as separate processes | Worker threads inside one Node.js process |

## Why does Chrome use one process per tab?
Fault isolation — if one tab (process) crashes, other tabs survive. If tabs were just threads, one crashing thread could bring the whole browser down.

## Why do web servers use threads (or async) instead of processes per request?
Because creating a full process per request is too slow/expensive (memory + creation overhead) at high request volume — threads (and async I/O) are far cheaper.

## Common interview question
> "When would you choose multiple processes over multiple threads?"

Answer: when you need **fault isolation** or want to bypass a language's concurrency limits (e.g., Python's GIL — the Global Interpreter Lock prevents true CPU parallelism across threads in one process, so Python uses `multiprocessing` for CPU-bound parallel work).

## Common interview question
> "What is the Global Interpreter Lock (GIL) in Python?"

Answer: A mutex that ensures only one thread executes Python bytecode at a time in CPython — meaning Python threads are great for I/O-bound work (they release the GIL during I/O waits) but don't give real parallel speedup for CPU-bound work. Use `multiprocessing` instead for CPU-heavy parallel tasks in Python.
