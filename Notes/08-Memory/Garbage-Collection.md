# Garbage Collection

## What is it?
An automatic memory management technique where the runtime (JVM, CLR, Python interpreter, JS engine) reclaims heap memory that's no longer reachable/used by the program — so you don't manually `free()` it yourself.

## Why care?
Java, C#, Python, JavaScript, Go — most languages you'll use professionally have GC. Understanding it explains memory leaks (yes, they still happen with GC!), GC pauses affecting latency, and tuning knobs for performance-critical apps.

## How it generally works (tracing GC, most common)
1. Start from **roots** (local variables, static variables, CPU registers).
2. Traverse all reachable objects (follow references).
3. Anything **not reached** is garbage → reclaim its memory.

## Common algorithms
- **Mark-and-Sweep**: mark all reachable objects, then sweep (free) everything unmarked.
- **Generational GC**: most objects die young (short-lived), so memory is split into "young" and "old" generations — young generation is collected frequently and cheaply, old generation rarely. Used by JVM, .NET, V8 (Node/Chrome).
- **Reference Counting**: each object tracks how many references point to it; reaches 0 → freed immediately. Used by Python (CPython) and Swift. Weakness: can't handle **circular references** on its own (Python has a supplementary cycle collector to handle this).

## Memory leaks still happen with GC!
GC only frees **unreachable** memory. If you keep an unnecessary reference alive (e.g., a global list that keeps growing, or event listeners never removed), the GC can't collect it — that's a "logical" memory leak.
```python
cache = []  # global list

def process(item):
    cache.append(item)   # never removed — grows forever, a classic GC-language memory leak
```

## GC pauses ("stop-the-world")
Some GC phases pause all application threads to safely scan memory — this can cause latency spikes in production, especially for large heaps. This is why performance-critical Java/C# services tune GC settings (e.g., switching to G1GC or ZGC in Java for lower pause times).

## Checking GC activity
```bash
# Java
java -Xlog:gc -jar app.jar

# .NET
dotnet-counters monitor --process-id <pid>

# Node.js
node --trace-gc app.js
```

## Practical example
A Node.js API slowly getting slower over days of uptime, with memory climbing steadily? Classic leak symptom — take heap snapshots (`node --inspect` + Chrome DevTools) and look for objects that keep growing (unclosed event listeners, growing caches/arrays) and never get released.
