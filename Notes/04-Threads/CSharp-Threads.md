# Threads in C# (.NET)

## What is it?
.NET offers threading via `Thread`, `Task`/`async-await` (Task Parallel Library), and `ThreadPool` — the modern, recommended way is `async/await` with `Task`.

## Why care?
If you're a .NET/ASP.NET Core dev, this is your daily bread — API endpoints, background jobs, and I/O calls all lean on this model.

## Raw Thread (low-level, rarely needed directly)
```csharp
using System;
using System.Threading;

Thread t = new Thread(() => {
    Console.WriteLine("Running in a new thread: " + Thread.CurrentThread.ManagedThreadId);
});
t.Start();
t.Join();  // wait for it to finish
```

## Task (preferred, higher-level)
```csharp
using System.Threading.Tasks;

Task task1 = Task.Run(() => Console.WriteLine("Task 1 running"));
Task task2 = Task.Run(() => Console.WriteLine("Task 2 running"));
await Task.WhenAll(task1, task2);
```

## async/await — for I/O, NOT for CPU work
```csharp
public async Task<string> GetDataAsync(HttpClient client, string url) {
    string result = await client.GetStringAsync(url);  // frees the thread while waiting on network
    return result;
}
```
**Key insight**: `async/await` doesn't necessarily create a new OS thread — for I/O-bound work, it frees the current thread to do other work while waiting, then resumes when the I/O completes. This is why ASP.NET Core can handle thousands of concurrent requests with a small thread pool.

## CPU-bound vs I/O-bound
- **CPU-bound** (heavy computation) → use `Task.Run()` to offload to the thread pool.
- **I/O-bound** (DB calls, HTTP calls, file reads) → use `async/await` — don't waste a thread just waiting.

## Practical example
An ASP.NET Core controller calling a database:
```csharp
[HttpGet]
public async Task<IActionResult> GetUsers() {
    var users = await _dbContext.Users.ToListAsync();  // thread freed during DB wait
    return Ok(users);
}
```
