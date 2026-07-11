# Practice — Deadlocks

1. Reproduce a real deadlock in code: two threads, two locks, opposite acquisition order (see `Theory.md` example). Run it and watch it hang — kill with `Ctrl+C`.
2. Fix it using lock ordering (Strategy 1 in `Prevention.md`). Run it 50 times in a loop to confirm it never hangs.
3. Fix it a different way using `tryLock`/timeout instead (Strategy 2). Compare the two approaches — which is simpler? Which is more robust?
4. Work through the Banker's Algorithm worked example by hand, then modify the numbers (change P2's Max to 8) and redo the safety check.
5. Research: search for "deadlock detected" in PostgreSQL or MySQL docs — read one real example of the error message format, and write down what your application code should do when it receives this error.

✅ Done? Move to `08-Memory`.
