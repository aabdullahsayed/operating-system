# Shared Memory

## What is it?
The **fastest** form of inter-process communication (IPC) — two or more processes map the *same* physical memory region into their own virtual address spaces, allowing direct read/write without copying data through the kernel (unlike pipes/sockets).

## Why care?
When IPC speed really matters (high-throughput data pipelines, real-time systems), shared memory avoids the overhead of copying data between processes. It's also the underlying mechanism for things like memory-mapped files.

## Why it's fast
Pipes/sockets require the kernel to copy data from process A's memory → kernel buffer → process B's memory (2 copies). Shared memory has **zero copies** after setup — both processes literally read/write the same physical RAM.

## POSIX shared memory (C example)
```c
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>
#include <string.h>

int main() {
    int fd = shm_open("/my_shared_mem", O_CREAT | O_RDWR, 0666);
    ftruncate(fd, 4096);   // set size

    char* ptr = mmap(0, 4096, PROT_WRITE | PROT_READ, MAP_SHARED, fd, 0);
    strcpy(ptr, "Hello from shared memory!");

    // another process can now shm_open("/my_shared_mem", ...) and read this
    return 0;
}
```

## The catch: you need your own synchronization
Shared memory gives you raw shared access — it does **NOT** protect against race conditions. You must pair it with semaphores or mutexes (often ones specifically designed to work across process boundaries, e.g. POSIX named semaphores) to coordinate access safely.

## Real-world usage
- **Redis** (in some configurations) and other in-memory data stores use shared memory concepts for speed.
- **Database systems** (PostgreSQL) use shared memory segments for their buffer cache, accessible by multiple backend processes.
- **Memory-mapped files** (`mmap`) — see `mmap.md` — are a related, very common pattern.

## Practical example
PostgreSQL's `shared_buffers` setting configures a shared memory region that all PostgreSQL worker processes read/write directly — this is why PostgreSQL can serve many concurrent connections (each its own OS process) efficiently without constantly copying cached data between them.
