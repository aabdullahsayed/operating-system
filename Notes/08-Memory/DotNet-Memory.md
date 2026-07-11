# .NET Memory Management

## What is it?
.NET (C#) uses a **generational, tracing garbage collector** managing the **managed heap**, plus unmanaged resources (files, sockets, DB connections) that need explicit cleanup via `IDisposable`/`using`.

## Why care?
If you're building ASP.NET Core APIs or any C# service, understanding this prevents memory leaks, `ObjectDisposedException` bugs, and helps you reason about GC pauses under load.

## Generations (Gen 0, 1, 2)
- **Gen 0**: newly allocated objects — collected very frequently, very fast.
- **Gen 1**: objects that survived one Gen 0 collection — buffer zone.
- **Gen 2**: long-lived objects — collected rarely, more expensive when it happens.
- **Large Object Heap (LOH)**: objects ≥ 85,000 bytes go here directly, collected as part of Gen 2 (can cause fragmentation).

```
new object → Gen0 → (survives) → Gen1 → (survives) → Gen2
```
Most objects die in Gen 0 — this generational assumption is why GC is fast in practice.

## IDisposable and using (unmanaged resources)
The GC only manages **memory**. Things like open file handles, DB connections, and network sockets are **unmanaged resources** and must be released explicitly:
```csharp
using (var connection = new SqlConnection(connStr)) {
    connection.Open();
    // work with connection
}   // Dispose() automatically called here, even on exception
```
Or the newer syntax:
```csharp
using var connection = new SqlConnection(connStr);
connection.Open();
// Dispose() called at end of enclosing scope
```

## Common leak: forgetting to unsubscribe from events
```csharp
publisher.SomeEvent += Handler;   // subscriber now referenced by publisher
// if publisher outlives subscriber and you never do:
// publisher.SomeEvent -= Handler;
// the subscriber object can never be garbage collected — a leak!
```

## Checking memory usage
```bash
dotnet-counters monitor --process-id <pid>   # live GC & memory stats
dotnet-gcdump collect -p <pid>                 # heap dump for analysis
dotnet-trace collect -p <pid>                   # detailed performance trace
```

## Practical example
A long-running ASP.NET Core service with a static `List<T>` cache that keeps growing without eviction is a classic .NET memory leak — the GC dutifully keeps it alive because it's still reachable via the static reference.
