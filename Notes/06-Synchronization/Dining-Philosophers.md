# Dining Philosophers Problem

## What is it?
A classic illustration of **deadlock** and **resource contention**: 5 philosophers sit at a round table, each needs **2 forks** (shared with neighbors) to eat, but there are only 5 forks total.

## Why care?
It's the canonical way to teach deadlock — where every philosopher grabs their left fork and waits forever for their right fork (or vice versa), and nobody can eat. It's asked in interviews to test your understanding of resource ordering and deadlock prevention.

## The naive (broken) solution
```python
import threading

forks = [threading.Lock() for _ in range(5)]

def philosopher(i):
    left = forks[i]
    right = forks[(i + 1) % 5]
    while True:
        left.acquire()     # picks up left fork
        right.acquire()    # picks up right fork — DEADLOCK RISK!
        print(f"Philosopher {i} is eating")
        right.release()
        left.release()
```
**Problem**: if all 5 philosophers grab their left fork at the exact same time, everyone is stuck waiting for their right fork forever → **deadlock**.

## Fix 1: Resource ordering (break the cycle)
Make one philosopher pick up forks in the opposite order:
```python
def philosopher(i):
    if i == 4:  # last philosopher picks right fork first
        first, second = forks[(i + 1) % 5], forks[i]
    else:
        first, second = forks[i], forks[(i + 1) % 5]
    first.acquire()
    second.acquire()
    print(f"Philosopher {i} is eating")
    second.release()
    first.release()
```
This breaks the circular wait condition — one of the 4 necessary conditions for deadlock (see `07-Deadlocks/Theory.md`).

## Fix 2: Limit concurrent diners (semaphore)
Only allow 4 philosophers to attempt eating at once (with 5 forks, at least one will always succeed):
```python
room = threading.Semaphore(4)   # max 4 of 5 philosophers can try at once

def philosopher(i):
    with room:
        forks[i].acquire()
        forks[(i+1)%5].acquire()
        print(f"Philosopher {i} is eating")
        forks[(i+1)%5].release()
        forks[i].release()
```

## Practical analogy
Replace "forks" with "database row locks" — two transactions each locking rows in a different order is exactly how real database deadlocks happen in production.
