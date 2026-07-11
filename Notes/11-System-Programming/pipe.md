# pipe()

## What is it?
A `pipe` is a unidirectional communication channel between two processes — one writes, the other reads, in FIFO order (First In, First Out). It's the mechanism behind the shell's `|` operator.

## Why care?
Understanding pipes explains inter-process communication (IPC) fundamentals and exactly what happens when you chain shell commands with `|`.

## Shell-level pipes (what you use daily)
```bash
ps aux | grep node | wc -l
```
Each command runs as a separate process; the OS connects stdout of one to stdin of the next via a kernel-managed pipe buffer.

## C-level pipe() system call
```c
#include <unistd.h>
#include <stdio.h>

int main() {
    int fd[2];   // fd[0] = read end, fd[1] = write end
    pipe(fd);

    pid_t pid = fork();
    if (pid == 0) {
        // CHILD: writes to the pipe
        close(fd[0]);                    // don't need the read end
        write(fd[1], "Hello parent!", 13);
        close(fd[1]);
    } else {
        // PARENT: reads from the pipe
        close(fd[1]);                    // don't need the write end
        char buffer[100];
        int n = read(fd[0], buffer, sizeof(buffer));
        buffer[n] = '\0';
        printf("Parent received: %s\n", buffer);
        close(fd[0]);
    }
    return 0;
}
```

## Key characteristics
- **Unidirectional**: data flows one way only (need two pipes for bidirectional communication).
- **In-kernel buffer**: has limited capacity (commonly 64KB on Linux) — if the buffer fills, the writer blocks until the reader consumes data.
- **Related processes only** (typically parent/child via fork) — for unrelated processes, use a **named pipe** (FIFO, created with `mkfifo`) instead.

## Named pipes (FIFOs) — for unrelated processes
```bash
mkfifo /tmp/mypipe
# Terminal 1:
cat /tmp/mypipe
# Terminal 2:
echo "hello" > /tmp/mypipe
```

## Practical example
`docker logs myapp | grep ERROR | tail -20` chains 3 processes together via 2 pipes — exactly this mechanism, at the shell level.
