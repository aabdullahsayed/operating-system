# Benchmarking

## What is it?
Systematically measuring how a system performs under controlled load — throughput (requests/sec), latency (response time), and resource usage — to compare changes objectively rather than guessing.

## Why care?
"I think this change made it faster" isn't good enough for production decisions. Benchmarking gives you real numbers to justify (or catch regressions in) performance work.

## HTTP load testing tools
```bash
# Apache Bench — simple, built-in on many systems
ab -n 1000 -c 50 http://localhost:8080/api/users
# -n = total requests, -c = concurrency level

# wrk — more modern, more accurate under high concurrency
wrk -t4 -c100 -d30s http://localhost:8080/api/users
# -t = threads, -c = connections, -d = duration
```

## Reading `ab` output
```
Requests per second:    842.15 [#/sec] (mean)
Time per request:       59.4 [ms] (mean)
```
Focus on: **requests/sec** (throughput) and **percentile latencies** (p50/p95/p99) — averages hide tail latency problems that real users experience.

## Benchmarking code directly (not over HTTP)
```python
import timeit

result = timeit.timeit("my_function()", globals=globals(), number=1000)
print(f"Average time: {result/1000*1000:.4f} ms")
```
```bash
# Or from the shell
time python3 myscript.py
```

## Golden rules of benchmarking
1. **Warm up first** — run a few iterations before measuring; caches/JIT compilers need to "settle."
2. **Run multiple times** — take median/percentiles, not a single sample (system noise varies run to run).
3. **Match production conditions** — testing against `localhost` with no network latency isn't representative of real-world usage.
4. **Change one variable at a time** — otherwise you can't attribute the performance difference to the right cause.

## Practical example
Before optimizing a slow endpoint, run `wrk -t4 -c50 -d30s <url>` to get a baseline p99 latency. After your fix, run the exact same command again — compare p99 numbers directly, not gut feeling.
