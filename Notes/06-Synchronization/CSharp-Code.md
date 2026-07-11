# C# Synchronization Code Reference

## lock statement (simplest mutex)
```csharp
private readonly object _lock = new object();
private int counter = 0;

void Increment() {
    lock (_lock) {
        counter++;
    }
}
```

## SemaphoreSlim (limit concurrent access)
```csharp
using System.Threading;

SemaphoreSlim semaphore = new SemaphoreSlim(3); // max 3 concurrent

async Task DoWorkAsync() {
    await semaphore.WaitAsync();
    try {
        // critical section — max 3 threads/tasks here at once
        await Task.Delay(1000);
    } finally {
        semaphore.Release();
    }
}
```

## Monitor (what `lock` compiles down to)
```csharp
Monitor.Enter(_lock);
try {
    counter++;
} finally {
    Monitor.Exit(_lock);
}
```
`lock(obj) { ... }` is just syntactic sugar for the `try/finally` version above — guarantees the lock is always released even if an exception is thrown.

## ConcurrentDictionary / ConcurrentQueue (thread-safe collections)
Instead of manually locking around a `Dictionary`, use built-in thread-safe types:
```csharp
using System.Collections.Concurrent;

var dict = new ConcurrentDictionary<string, int>();
dict.AddOrUpdate("key", 1, (k, oldValue) => oldValue + 1);   // atomic
```

## Producer-Consumer with BlockingCollection
```csharp
using System.Collections.Concurrent;

var buffer = new BlockingCollection<int>(boundedCapacity: 5);

// Producer
Task.Run(() => {
    for (int i = 0; i < 10; i++) buffer.Add(i);  // blocks if full
    buffer.CompleteAdding();
});

// Consumer
Task.Run(() => {
    foreach (var item in buffer.GetConsumingEnumerable()) {  // blocks if empty
        Console.WriteLine($"Consumed {item}");
    }
});
```

## Practical example
ASP.NET Core apps rarely need raw `lock` — prefer `ConcurrentDictionary` for caches and `SemaphoreSlim` for throttling outbound API calls (e.g., limiting concurrent calls to a rate-limited third-party API).
