# Race Conditions

## What is it?
A **race condition** happens when two or more threads access shared data at the same time, and the final result depends on the unpredictable order of execution ("who wins the race").

## Why care?
This is one of the most common — and hardest to debug — categories of bugs in concurrent code. It's also a classic interview topic.

## Classic example (C-like pseudocode)
```c
int counter = 0;

void increment() {
    counter = counter + 1;   // NOT atomic! This is really 3 steps:
                              // 1. read counter
                              // 2. add 1
                              // 3. write counter back
}
```
If two threads call `increment()` "simultaneously":
```
Thread A: reads counter (0)
Thread B: reads counter (0)
Thread A: writes counter = 1
Thread B: writes counter = 1
```
Expected final value: `2`. Actual: `1`. **One increment was lost.**

## Real-world example
Two requests hitting "decrease inventory count by 1" for the last item in stock at the same time — without protection, both could read `count = 1`, both decrement, and both think the purchase succeeded → overselling.

## How to fix it
1. **Mutex/lock** — only one thread can touch the shared variable at a time (see `06-Synchronization/Mutex.md`).
2. **Atomic operations** — hardware-guaranteed single-step read-modify-write (e.g., `AtomicInteger` in Java, `Interlocked.Increment` in C#).
3. **Avoid shared mutable state** — prefer message passing or immutable data (functional-style concurrency).

## Fixed example (C# atomic)
```csharp
using System.Threading;
int counter = 0;
Interlocked.Increment(ref counter);   // guaranteed atomic, no race
```

## Detecting race conditions
They're notoriously hard to catch because they often only appear under specific timing/load. Tools: Google's ThreadSanitizer (TSan), Java's `-Xcheck:jni`, stress-testing with high concurrency.
