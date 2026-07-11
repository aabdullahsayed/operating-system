# mmap()

## What is it?
`mmap()` maps a file (or device, or anonymous memory) directly into a process's virtual address space — letting you read/write a file using normal memory operations (pointer access) instead of `read()`/`write()` system calls.

## Why care?
Massively used for performance: databases, big-data tools, and language runtimes use `mmap` to handle large files efficiently without loading everything into RAM at once, relying on the OS's paging system to load data on demand.

## Basic example (C)
```c
#include <sys/mman.h>
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int main() {
    int fd = open("largefile.txt", O_RDONLY);
    off_t size = lseek(fd, 0, SEEK_END);   // get file size

    char* data = mmap(NULL, size, PROT_READ, MAP_PRIVATE, fd, 0);

    printf("First 20 bytes: %.20s\n", data);   // just read it like memory!

    munmap(data, size);
    close(fd);
    return 0;
}
```

## Why it's efficient
- No need to `read()` the whole file into a buffer upfront — the OS loads pages **lazily**, only when actually accessed (leveraging demand paging, see `08-Memory/Paging.md`).
- Multiple processes mapping the same file **share the same physical pages** in RAM (the OS's page cache) — very memory-efficient for shared read-only data.
- Writing to a `MAP_SHARED` mapping writes back to the actual file — no explicit `write()` calls needed.

## MAP_PRIVATE vs MAP_SHARED
| | MAP_PRIVATE | MAP_SHARED |
|---|---|---|
| Writes visible to other processes? | No (copy-on-write) | Yes |
| Writes persist to the file? | No | Yes |
| Use case | Loading a read-only file, or private scratch modifications | Shared data / writable memory-mapped file |

## Where you've already used this without knowing
- **Loading shared libraries** (`.so` files) — the OS `mmap`s them so multiple processes running the same program share the library's code pages in RAM.
- **Databases** (SQLite, LMDB) often `mmap` their data files directly for speed.
- **Java/Node/Python** big-file libraries often use `mmap` under the hood for memory-efficient large file processing.

## Practical example
Processing a 10GB log file without loading it all into RAM: `mmap` it, then scan through it as if it were a giant in-memory buffer — the OS pages in only the parts you actually touch.
