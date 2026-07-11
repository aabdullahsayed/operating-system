# exec() family

## What is it?
The `exec*()` family of system calls **replaces** the current process's memory (code, data, stack) with a new program — same PID, entirely different program running.

## Why care?
Combined with `fork()`, this is how every command you run in a shell actually executes. Understanding it clarifies "why does my shell script behave differently with `exec` vs without it."

## Key variants
| Function | Meaning |
|---|---|
| `execl` | pass arguments as a **l**ist |
| `execv` | pass arguments as a **v**ector (array) |
| `execlp` / `execvp` | search **p**ath (`$PATH`) for the executable name |
| `execle` / `execve` | also let you specify a custom **e**nvironment |

## Example
```c
#include <unistd.h>

int main() {
    printf("About to become 'ls'...\n");
    execlp("ls", "ls", "-l", "/home", NULL);   // NULL-terminated argument list
    // Code below this line NEVER runs if exec succeeds —
    // this process's memory has been entirely replaced.
    printf("This line only prints if exec FAILED.\n");
    return 1;
}
```

## exec() does NOT create a new process
This is the key distinction from `fork()`: same PID, same open file descriptors (unless marked close-on-exec), but completely new code/memory. If you want a **new process** running a new program, you need `fork()` + `exec()` together — `exec()` alone just transforms the current process.

## Shell-level `exec` (bash builtin)
```bash
exec ls -l          # replaces the CURRENT shell process with "ls -l" — the shell is gone after this
```
This is why Docker `ENTRYPOINT` scripts often end with `exec "$@"` — it makes the final command **become PID 1** directly (inheriting signal handling properly) instead of running as a child of a shell process that then just sits there uselessly.

## Practical example
```dockerfile
# entrypoint.sh
#!/bin/bash
echo "Setting up..."
exec "$@"    # replaces this shell script with the actual container command
             # so signals (SIGTERM on `docker stop`) reach the real app directly
```
