# Semaphore

## What is it?
A **semaphore** is a counter-based synchronization tool that allows **N threads** (not just 1) to access a resource simultaneously. A mutex is essentially a semaphore with count = 1 (binary semaphore).

## Why care?
Useful whenever you need to limit concurrent access to a *pool* of resources — e.g., limiting simultaneous database connections, or limiting concurrent downloads.

## How it works
- `wait()` / `acquire()` — decrements the counter; if it hits 0, further threads block.
- `signal()` / `release()` — increments the counter, waking a waiting thread if any.

## C example
```c
#include <semaphore.h>

sem_t sem;
sem_init(&sem, 0, 3);   // allow 3 concurrent threads

void* worker(void* arg) {
    sem_wait(&sem);      // acquire a slot (blocks if all 3 are taken)
    printf("Working...\n");
    sleep(1);
    sem_post(&sem);      // release the slot
    return NULL;
}
```

## Python example (connection pool limiter)
```python
import threading

# Only allow 5 threads to hit the "database" at once
db_semaphore = threading.Semaphore(5)

def query_database():
    with db_semaphore:
        # do the DB query — at most 5 threads here simultaneously
        pass
```

## Mutex vs Semaphore
| | Mutex | Semaphore |
|---|---|---|
| Count | Binary (locked/unlocked) | Any N |
| Ownership | Only the thread that locked it can unlock it | Any thread can signal/release |
| Use case | Protect one shared resource | Limit access to a pool of N resources |

## Practical example
A web scraper that must never make more than 10 simultaneous HTTP requests (to avoid rate-limiting) uses a semaphore initialized to 10 — each request acquires before firing, releases when done.
