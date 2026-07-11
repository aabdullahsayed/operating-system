# Practice — Threads

1. Compile and run the `pthread.md` example. Run it 5 times — does thread order change?
2. Modify the pthread example: spawn **5** threads instead of 2, each printing its own ID.
3. Reproduce a race condition in Python:
```python
import threading

counter = 0
def increment():
    global counter
    for _ in range(100000):
        counter += 1

threads = [threading.Thread(target=increment) for _ in range(2)]
for t in threads: t.start()
for t in threads: t.join()

print(counter)   # expected 200000 — is it?
```
4. Fix it using a `threading.Lock()`:
```python
lock = threading.Lock()
def increment():
    global counter
    for _ in range(100000):
        with lock:
            counter += 1
```
Run both versions multiple times and compare results.

5. Explain in your own words (write it down): why does the unlocked version sometimes give the correct answer anyway? (Hint: timing-dependent — the race doesn't *always* trigger.)

✅ Done? Move to `05-CPU-Scheduling`.
