# Monitors

## What is it?
A **monitor** is a higher-level synchronization construct: it bundles a mutex + condition variables into a single, safer abstraction, typically built into the language itself (Java's `synchronized`, C#'s `lock` + `Monitor` class, Python's `with lock:`).

## Why care?
Raw mutexes are error-prone (forget to unlock → deadlock). Monitors make correct usage the *default* — most modern languages give you monitor-style locking rather than raw mutex APIs.

## Condition Variables (the key addition over a plain mutex)
A condition variable lets a thread **wait** until some condition becomes true, without busy-looping (repeatedly checking in a loop, wasting CPU).

### Producer-Consumer pattern (using a monitor / condition variable)
```java
class Buffer {
    private Queue<Integer> queue = new LinkedList<>();
    private int capacity = 5;

    public synchronized void produce(int value) throws InterruptedException {
        while (queue.size() == capacity) {
            wait();              // release lock, sleep until notified
        }
        queue.add(value);
        notifyAll();             // wake up any waiting consumers
    }

    public synchronized int consume() throws InterruptedException {
        while (queue.isEmpty()) {
            wait();
        }
        int value = queue.poll();
        notifyAll();             // wake up any waiting producers
        return value;
    }
}
```

## C# equivalent
```csharp
private readonly object _lock = new object();
private Queue<int> queue = new Queue<int>();
private const int capacity = 5;

public void Produce(int value) {
    lock (_lock) {
        while (queue.Count == capacity) Monitor.Wait(_lock);
        queue.Enqueue(value);
        Monitor.PulseAll(_lock);
    }
}
```

## Why `while`, not `if`, before `wait()`?
Because when a thread wakes up, the condition might have changed again before it gets the lock back (another thread may have "stolen" the resource). Always **re-check the condition in a loop** after waking up — this is called "spurious wakeup" protection.

## Practical example
This exact pattern (`Producer-Consumer.md`) is the backbone of task queues, message brokers, and thread pools.
