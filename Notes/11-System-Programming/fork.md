# fork()

## What is it?
`fork()` is a system call that creates a new process (the **child**) as a near-exact copy of the calling process (the **parent**) — same code, same memory contents (via copy-on-write), separate address space and PID.

## Why care?
Every process on Linux (except PID 1) exists because of `fork()`. It's the foundation of `subprocess`, shell command execution (`&`, pipes), and how servers historically spawned worker processes.

## How it works
```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("Before fork, PID: %d\n", getpid());
    pid_t pid = fork();

    if (pid == 0) {
        printf("I'm the CHILD, PID: %d, Parent PID: %d\n", getpid(), getppid());
    } else if (pid > 0) {
        printf("I'm the PARENT, PID: %d, Child PID: %d\n", getpid(), pid);
    } else {
        perror("fork failed");
    }
    return 0;
}
```
`fork()` is called **once** but **returns twice**: once in the parent (returning the child's PID) and once in the child (returning 0). This is the single most confusing-but-important thing to internalize about `fork()`.

## Copy-on-write (COW) — why fork() is fast
Naively copying an entire process's memory on every fork would be extremely slow. Instead, Linux uses **copy-on-write**: parent and child initially *share* the same physical memory pages (marked read-only); only when either process **writes** to a page does the kernel actually copy it. This makes `fork()` cheap even for processes with large memory footprints.

## fork() + exec() pattern (how shells run commands)
```c
pid_t pid = fork();
if (pid == 0) {
    execlp("ls", "ls", "-l", NULL);   // child replaces itself with "ls"
} else {
    wait(NULL);                        // parent waits for child to finish
}
```
This exact pattern is what your shell does every time you type a command — `fork()` a child, then `exec()` replaces the child's memory with the new program.

## Practical example
`subprocess.Popen()` in Python, `child_process.spawn()` in Node — all ultimately call `fork()` + `exec()` under the hood on Linux/Mac.
