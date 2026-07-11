# pthreads (POSIX Threads in C)

## What is it?
`pthread` is the standard C library for creating and managing threads on Linux/Unix.

## Why care?
Understanding raw threads explains what's happening under higher-level abstractions (Java's `Thread`, Python's `threading`, C#'s `Task`).

## Basic example: create 2 threads
```c
#include <stdio.h>
#include <pthread.h>

void* print_message(void* arg) {
    char* msg = (char*)arg;
    printf("Thread says: %s\n", msg);
    return NULL;
}

int main() {
    pthread_t t1, t2;

    pthread_create(&t1, NULL, print_message, "Hello from thread 1");
    pthread_create(&t2, NULL, print_message, "Hello from thread 2");

    pthread_join(t1, NULL);   // wait for t1 to finish
    pthread_join(t2, NULL);   // wait for t2 to finish

    printf("Main thread: both threads done\n");
    return 0;
}
```

## Compile and run
```bash
gcc thread_example.c -o thread_example -lpthread
./thread_example
```
Note: output order between "Thread 1" and "Thread 2" is **not guaranteed** — that's the nature of concurrency, and exactly why race conditions happen.

## Key functions
| Function | Purpose |
|---|---|
| `pthread_create()` | start a new thread |
| `pthread_join()` | wait (block) until a thread finishes |
| `pthread_exit()` | terminate the calling thread |
| `pthread_mutex_lock/unlock()` | protect shared data (see `06-Synchronization`) |

## Practical example
A download manager could spawn one thread per file download, then `pthread_join` all of them before reporting "all downloads complete."
