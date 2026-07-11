# Practice — Synchronization

1. Take the broken race-condition example from `04-Threads/Race-Condition.md` and fix it with a mutex/lock in your language of choice.
2. Implement the Producer-Consumer pattern from scratch (don't use `queue.Queue` / `BlockingCollection`) using raw locks + condition variables in Python or C#.
3. Implement the naive Dining Philosophers solution, run it, and observe it hang (deadlock). Add a timeout or `Ctrl+C` to escape.
4. Fix the deadlock using the "resource ordering" trick from `Dining-Philosophers.md`. Run it 20 times in a loop to confirm it never hangs.
5. Explain in your own words: why is `while (condition) wait();` safer than `if (condition) wait();` in a monitor?

✅ Done? Move to `07-Deadlocks`.
