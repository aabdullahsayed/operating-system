# Process Life Cycle

## What is it?
The full journey of a process from creation to death, and what happens to system resources at each stage.

## Why care?
Explains real bugs: zombie processes clogging your process table, orphaned processes surviving their parent, and why servers sometimes need a full restart instead of just killing one process.

## The stages
1. **Creation** — parent calls `fork()` (Linux) which clones itself; the child then often calls `exec()` to load a new program's code.
2. **Ready** — process is loaded, waiting for the scheduler to give it CPU time.
3. **Running** — actively executing on a CPU.
4. **Waiting** — blocked on I/O, a lock, or a signal.
5. **Terminated** — process finishes (`exit()`), but its exit code sits in the process table until...
6. **Reaped** — the parent calls `wait()` to read the exit status, and the OS fully frees the process's slot.

## Zombie processes
If a child terminates but the parent never calls `wait()`, the child becomes a **zombie** — dead, but still listed in `ps` (state `Z`) because its exit code hasn't been collected.
```bash
ps aux | grep 'Z'    # find zombies
```
Zombies use almost no resources but signal a bug in the parent's code (not calling `wait()`/`waitpid()`).

## Orphan processes
If a **parent** dies before its child, the child becomes an **orphan** and gets adopted by `init`/`systemd` (PID 1), which will properly reap it when it eventually exits.

## Practical example
A web server that `fork()`s a worker per request but never reaps finished workers will slowly fill the process table with zombies — eventually hitting the OS's max-processes limit and crashing new request handling.
