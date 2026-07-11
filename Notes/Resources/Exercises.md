# Extra Exercises (Beyond Folder Practice Files)

Short, focused exercises to test specific understanding — good for quick review sessions.

## Processes & Threads
1. Write a program that spawns 10 child processes, each printing its own PID, and has the parent wait for all of them before exiting.
2. Explain (in writing, no code) why creating 10,000 OS threads to handle 10,000 concurrent connections is a bad design choice.

## Synchronization
3. Take any shared-counter race condition example and fix it 2 different ways: a lock, and an atomic operation. Compare their performance under high thread counts.
4. Explain why `while (condition) { wait(); }` is safer than `if (condition) { wait(); }` in a monitor pattern.

## Deadlocks
5. Design (on paper) a scenario involving 3 resources and 3 processes that deadlocks, then redesign it to avoid deadlock using consistent lock ordering.

## Memory
6. Write a program that deliberately overflows the stack via infinite recursion, and a separate program that deliberately leaks heap memory — observe both failure modes.
7. Explain the difference between "the GC hasn't run yet" and "an actual memory leak" — how would you tell them apart in a real running app?

## Storage
8. Explain why renaming a 10GB file is instant, but copying a 10GB file is slow — connect this to inodes and data blocks.

## Networking
9. Explain, step by step, what happens (in terms of sockets and the TCP handshake) when you type a URL into a browser and hit Enter, up until the first byte of the response arrives.

## Debugging
10. Given only a hanging process and no application logs, list (in order) which 3 tools from `12-Debugging` you'd reach for first, and why.

## Self-check
If you can answer all 10 without referring back to the folders, you have a genuinely solid working understanding of OS fundamentals for SDE work.
