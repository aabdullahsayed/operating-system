# Mutex (Mutual Exclusion Lock)

## What is it?
A **mutex** is a lock that allows only **one thread at a time** to access a shared resource ("critical section"). Any other thread trying to acquire it must wait until it's released.

## Why care?
This is THE primary tool to prevent race conditions (see `04-Threads/Race-Condition.md`). Nearly every concurrent system you'll build uses mutexes (or higher-level constructs built on them).

## How it works
```
Thread A: lock() → [critical section: modifies shared data] → unlock()
Thread B: lock() → BLOCKS until A unlocks → [critical section] → unlock()
```

## C example (pthread)
```c
#include <pthread.h>

pthread_mutex_t lock;
int counter = 0;

void* increment(void* arg) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&lock);
        counter++;              // protected — only one thread here at a time
        pthread_mutex_unlock(&lock);
    }
    return NULL;
}

int main() {
    pthread_mutex_init(&lock, NULL);
    pthread_t t1, t2;
    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    printf("Final counter: %d\n", counter);   // always 200000, thanks to the lock
    pthread_mutex_destroy(&lock);
    return 0;
}
```

## C# example
```csharp
private static readonly object _lock = new object();
private static int counter = 0;

void Increment() {
    lock (_lock) {
        counter++;
    }
}
```

## Golden rules
1. **Keep critical sections small** — the less code inside a lock, the less contention/waiting.
2. **Always unlock**, even on exceptions — use `try/finally` or RAII patterns.
3. **Never hold two locks** without a consistent ordering, or you risk deadlock (see `07-Deadlocks`).

## Common bug: forgetting to unlock
If an exception is thrown inside a critical section without proper cleanup, the mutex stays locked forever — every other thread waiting on it hangs. This is why languages provide safe patterns (`lock` in C#, `with lock:` in Python, RAII locks in C++).
