# C Process Example (fork/exec/wait)

## What is it?
Hands-on C code showing exactly how a new process is born — the real mechanism behind every `subprocess.run()`, `child_process.spawn()`, or shell command you've ever run.

## Why care?
High-level languages (Python's `subprocess`, Node's `child_process`) are just wrappers around `fork()` + `exec()` + `wait()`. Seeing the raw version demystifies "what actually happens" when your code spawns a process.

## Code: fork a child, run a command, wait for it
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    printf("Parent PID: %d\n", getpid());

    pid_t pid = fork();   // clone the current process

    if (pid < 0) {
        perror("fork failed");
        return 1;
    } else if (pid == 0) {
        // ---- CHILD process ----
        printf("Child PID: %d, Parent's PID: %d\n", getpid(), getppid());
        execlp("ls", "ls", "-l", NULL);   // replace child's code with "ls -l"
        perror("exec failed");             // only reached if exec fails
        return 1;
    } else {
        // ---- PARENT process ----
        int status;
        waitpid(pid, &status, 0);          // wait for child to finish
        printf("Child finished with status %d\n", WEXITSTATUS(status));
    }
    return 0;
}
```

## Compile and run
```bash
gcc fork_example.c -o fork_example
./fork_example
```

## What happens, step by step
1. `fork()` duplicates the process — now two processes exist, running the same code from that point.
2. `pid == 0` is true **only** in the child.
3. `execlp()` replaces the child's memory with the `ls` program — the child "becomes" `ls`.
4. The parent calls `waitpid()` — it blocks until the child exits, then reads its exit code.

## Practical connection
When Python runs `subprocess.run(["ls", "-l"])`, internally it does exactly this: fork → exec → wait.
