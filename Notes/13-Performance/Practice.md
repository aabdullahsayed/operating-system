# Practice — Performance

1. Run `uptime` and `nproc` on your machine — is your current load average high or low relative to your core count?
2. Start a CPU-heavy background task: `yes > /dev/null &` — watch it in `htop`, note its %CPU, then kill it (`kill %1`).
3. Run `du -ah ~ 2>/dev/null | sort -rh | head -10` — find your 10 largest files/folders in your home directory.
4. Install and run `ab` or `wrk` against a locally running server (e.g., `python3 -m http.server 8080`), and record the requests/sec.
5. Profile a slow Python script using `cProfile` — write a script with a deliberately slow function (e.g., a naive Fibonacci) and confirm the profiler correctly identifies it as the hot path.
6. Research: read about "p50 vs p99 latency" and explain in 2-3 sentences why average latency can be misleading for user experience.

✅ Done? Move to `14-SDE-Use-Cases`.
