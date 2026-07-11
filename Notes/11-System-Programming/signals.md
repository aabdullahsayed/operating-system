# Signals

## What is it?
A **signal** is an asynchronous notification sent to a process, usually to tell it something happened (interrupt, terminate, child exited, etc.) — a lightweight form of inter-process communication for events, not data.

## Why care?
`Ctrl+C` to stop a program, gracefully shutting down a server on deployment (`SIGTERM`), handling `Ctrl+Z` — all signals. Also crucial for writing services that shut down cleanly (flush logs, close DB connections) instead of dying mid-operation.

## Common signals
| Signal | Number | Default action | Meaning |
|---|---|---|---|
| `SIGINT` | 2 | Terminate | Sent by `Ctrl+C` |
| `SIGTERM` | 15 | Terminate | Polite "please exit" (default for `kill`) |
| `SIGKILL` | 9 | Terminate | Force kill — **cannot be caught or ignored** |
| `SIGSTOP` | 19 | Stop | Pause process — cannot be caught |
| `SIGCONT` | 18 | Continue | Resume a stopped process |
| `SIGCHLD` | 17 | Ignore | Sent to parent when a child process terminates |
| `SIGHUP` | 1 | Terminate | Originally "terminal hung up"; often repurposed to mean "reload config" |

## Handling signals in code (graceful shutdown pattern)
```python
import signal, sys, time

def handle_sigterm(signum, frame):
    print("Received SIGTERM — cleaning up before exit...")
    # close DB connections, flush logs, etc.
    sys.exit(0)

signal.signal(signal.SIGTERM, handle_sigterm)

while True:
    print("Working...")
    time.sleep(1)
```
Test it:
```bash
python3 app.py &
kill %1              # sends SIGTERM — your handler runs first
```

## Why SIGKILL can't be caught
It's intentionally impossible to handle/ignore — it's the OS's "no matter what, stop now" mechanism, used as a last resort when a process is unresponsive even to SIGTERM.

## Practical example
Kubernetes sends `SIGTERM` to a pod's main process on shutdown, waits a grace period (commonly 30s), then sends `SIGKILL` if it hasn't exited. **This is exactly why production apps need SIGTERM handlers** — to close connections and finish in-flight requests gracefully within that window, instead of being forcefully killed mid-request.
