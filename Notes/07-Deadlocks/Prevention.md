# Deadlock Prevention

## What is it?
Designing your system so that deadlock is **structurally impossible** — the most practical, widely-used approach in real SDE work (vs. detection or avoidance).

## Strategy 1: Lock ordering (breaks circular wait)
Always acquire multiple locks in the same, globally-agreed order.
```python
# BAD: order depends on which account is "from" vs "to"
def transfer(from_acc, to_acc, amount):
    with from_acc.lock:
        with to_acc.lock:
            ...

# GOOD: always lock in a consistent order (e.g., by account ID)
def transfer(from_acc, to_acc, amount):
    first, second = sorted([from_acc, to_acc], key=lambda a: a.id)
    with first.lock:
        with second.lock:
            ...
```
This is the exact fix used in the Dining Philosophers problem.

## Strategy 2: Lock timeouts (breaks no-preemption)
```python
if lock.acquire(timeout=2):
    try:
        # do work
        pass
    finally:
        lock.release()
else:
    # couldn't get the lock in time — back off, retry, or fail gracefully
    print("Could not acquire lock, retrying...")
```
This avoids permanent hangs — if you can't get all needed locks quickly, give up and retry instead of holding what you have forever.

## Strategy 3: Acquire all locks at once (breaks hold-and-wait)
Instead of grabbing lock A, doing work, then trying for lock B, request everything you need upfront (or none at all).

## Strategy 4: Minimize lock scope
The less time you hold a lock and the fewer locks you hold simultaneously, the lower your deadlock risk. Prefer single-lock designs when possible.

## Strategy 5: Use higher-level, deadlock-free primitives
Prefer thread-safe collections (`ConcurrentDictionary`, `queue.Queue`) or actor-model / message-passing designs (no shared locks at all) over manual multi-lock code.

## Real-world example
Bank transfer systems (moving money between two accounts) are the textbook case for lock ordering — this exact pattern appears in countless real production codebases and interview questions.
