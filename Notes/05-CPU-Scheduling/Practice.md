# Practice — CPU Scheduling

1. Manually solve all 4 problems in `Scheduling-Problems.md` **before** revealing the solutions.
2. On your own Linux machine, check current process priorities:
```bash
ps -el | awk '{print $4, $14}' | head -10   # PRI (priority) and CMD columns
```
3. Start a CPU-heavy background task and lower its priority:
```bash
nice -n 15 yes > /dev/null &
top    # observe its %CPU relative to other processes; press q to quit
kill %1    # stop it when done
```
4. Explain in your own words: why would a video game process want a *higher* priority than a background virus scanner?
5. Research question: look up "Linux CFS scheduler vruntime" — write 3 sentences summarizing how it decides what runs next.

✅ Done? Move to `06-Synchronization`.
