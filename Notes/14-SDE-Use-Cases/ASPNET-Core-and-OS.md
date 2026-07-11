# ASP.NET Core and the OS

## What is it?
A look at how ASP.NET Core (the modern .NET web framework) leverages OS-level concepts you've already learned — threading, async I/O, memory management — to serve requests efficiently.

## Why care?
If you're a .NET developer, this ties the entire repo directly back to your daily framework.

## Kestrel's threading model
ASP.NET Core's built-in web server, **Kestrel**, uses .NET's `ThreadPool` combined with `async/await` for I/O-bound work (database calls, HTTP calls to other services) — directly applying the concepts from `04-Threads/CSharp-Threads.md`. This is why the golden rule in ASP.NET Core is:

```csharp
// GOOD — frees the thread during the DB wait, thread pool serves other requests meanwhile
public async Task<IActionResult> GetUser(int id) {
    var user = await _dbContext.Users.FindAsync(id);
    return Ok(user);
}

// BAD — blocks a thread pool thread for the entire DB call duration, wasting capacity
public IActionResult GetUserSync(int id) {
    var user = _dbContext.Users.Find(id);   // synchronous, blocking
    return Ok(user);
}
```
Using `.Result` or `.Wait()` on a Task synchronously (forcing async code to block) is a classic ASP.NET Core performance anti-pattern — it can even cause **thread pool starvation** under load, where all available threads are blocked waiting on I/O instead of freed to handle other requests.

## Garbage collection tuning (see `08-Memory/DotNet-Memory.md`)
High-throughput ASP.NET Core services often configure **Server GC mode** (`<ServerGarbageCollection>true</ServerGarbageCollection>` in the `.csproj`) instead of the default Workstation GC — Server GC uses multiple threads and per-core heaps, better suited for multi-core server workloads with high allocation rates.

## Kestrel + reverse proxy (Nginx pattern)
In production, ASP.NET Core apps typically run behind a reverse proxy (Nginx, or a cloud load balancer) — directly reflecting the event-driven-frontend + application-backend pattern discussed in `Why-Nginx-Is-Event-Driven.md`. Kestrel handles the app logic; the reverse proxy handles massive concurrent connection fan-out, TLS termination, and static file serving efficiently.

## Container deployment (see `How-Docker-Uses-Namespaces.md`)
ASP.NET Core apps are commonly deployed in Docker containers — meaning your app's process runs inside Linux namespaces/cgroups even if you develop on Windows, which is why understanding container resource limits (`--memory`, `--cpus`) directly affects .NET's GC heap sizing and thread pool behavior in production.

## Practical example
A slow ASP.NET Core API under load, with high thread pool queue length in monitoring? Classic diagnosis: search the codebase for `.Result` or `.Wait()` calls on Tasks — these synchronous-over-async patterns are a leading real-world cause of thread pool exhaustion in .NET services.
