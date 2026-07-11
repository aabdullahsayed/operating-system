# Interview Coding Problems — OS Concepts

Practical coding exercises that test OS understanding, not just algorithm memorization.

## 1. Producer-Consumer with a bounded buffer
**Prompt**: Implement a thread-safe bounded buffer (max size N) where producers block when full and consumers block when empty, without busy-waiting.
**Tests**: Understanding of condition variables/semaphores, avoiding race conditions, avoiding busy-wait CPU waste.
**Reference**: `06-Synchronization/Producer-Consumer.md`

## 2. Fix a race condition
**Prompt**: You're given code where multiple threads increment a shared counter, and the final result is wrong. Fix it.
```python
counter = 0
def increment():
    global counter
    for _ in range(100000):
        counter += 1
# spawn 4 threads calling increment(), join them, print(counter)
```
**Expected fix**: Add a `threading.Lock()` around the critical section, OR use `threading.local()` per-thread counters summed at the end (avoids locking overhead entirely — discuss both trade-offs).

## 3. Detect and fix a deadlock
**Prompt**: Given two threads that lock two shared resources in opposite order, causing intermittent deadlock, fix it.
**Expected fix**: Consistent lock ordering (see `07-Deadlocks/Prevention.md`), or `tryLock` with timeout + backoff.

## 4. Implement a simple LRU cache with thread-safety
**Prompt**: Implement an LRU (Least Recently Used) cache that's safe for concurrent access from multiple threads.
**Tests**: Combining a data structure (hash map + doubly linked list, or `OrderedDict` in Python) with proper locking around all read/write operations.

## 5. Simulate the Dining Philosophers problem
**Prompt**: Implement 5 philosophers sharing 5 forks such that the program never deadlocks, and explain your chosen strategy.
**Reference**: `06-Synchronization/Dining-Philosophers.md`

## 6. Rate limiter using a semaphore
**Prompt**: Implement a function that ensures no more than N calls to an external API happen concurrently, queueing/blocking additional callers beyond that limit.
```python
import threading

api_semaphore = threading.Semaphore(5)

def call_external_api():
    with api_semaphore:
        # at most 5 concurrent calls here
        pass
```

## 7. Write a fork()+exec() based command runner in C
**Prompt**: Write a C program that takes a command as a string, forks a child, execs the command in the child, and the parent waits and prints the exit code.
**Reference**: `11-System-Programming/fork.md` and `exec.md`

## Tip for interviews
When solving these, **narrate your thinking about OS concepts explicitly** ("I'm using a lock here to prevent a race condition on this shared counter, because...") — interviewers are testing whether you understand *why*, not just whether the code compiles.
