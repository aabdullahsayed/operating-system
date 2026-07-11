# Producer-Consumer Problem

## What is it?
A classic synchronization problem: one or more **producer** threads generate data into a shared buffer, and one or more **consumer** threads take data out — safely, without overflow, underflow, or race conditions.

## Why care?
This exact pattern underlies message queues (Kafka, RabbitMQ), thread pools, and any pipeline/streaming system. Extremely common interview question.

## The 3 things that can go wrong without synchronization
1. Producer adds to a **full** buffer → overflow / data loss
2. Consumer removes from an **empty** buffer → crash / garbage data
3. Two producers (or two consumers) racing on the same buffer index → corrupted data

## Solution outline
- A **mutex** protects the buffer itself (only one thread touches it at a time).
- Two **semaphores** (or condition variables) track "empty slots" and "filled slots."

## Python implementation (using Semaphore + Lock)
```python
import threading, queue, time, random

buffer = queue.Queue(maxsize=5)   # Python's Queue is already thread-safe internally!

def producer():
    for i in range(10):
        buffer.put(i)             # blocks automatically if buffer is full
        print(f"Produced {i}")
        time.sleep(random.random())

def consumer():
    for _ in range(10):
        item = buffer.get()       # blocks automatically if buffer is empty
        print(f"Consumed {item}")
        time.sleep(random.random())

t1 = threading.Thread(target=producer)
t2 = threading.Thread(target=consumer)
t1.start(); t2.start()
t1.join(); t2.join()
```
Note: Python's `queue.Queue` already implements the mutex + condition-variable logic internally — that's *why* it's "thread-safe." Understanding the theory tells you *why* you don't need to write your own locking here.

## Manual version (to understand internals)
```python
import threading

buffer = []
capacity = 5
lock = threading.Lock()
not_full = threading.Condition(lock)
not_empty = threading.Condition(lock)

def produce(item):
    with not_full:
        while len(buffer) == capacity:
            not_full.wait()
        buffer.append(item)
        not_empty.notify()

def consume():
    with not_empty:
        while len(buffer) == 0:
            not_empty.wait()
        item = buffer.pop(0)
        not_full.notify()
        return item
```

## Practical example
Kafka producers write messages to a topic (buffer); consumers read them at their own pace — the broker handles backpressure similarly to this pattern at massive scale.
