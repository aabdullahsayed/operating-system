# Practice — System Programming

1. Compile and run the `fork.md` example. Add a `sleep(1)` in the child before it prints, and observe interleaving with the parent's output across multiple runs.
2. Combine fork + exec: modify the example to have the child run `execlp("date", "date", NULL)` instead of just printing.
3. Compile and run the `pipe.md` example — confirm the parent correctly receives "Hello parent!" from the child.
4. Write a Python signal handler (see `signals.md`) for `SIGINT` that prints "Caught Ctrl+C, cleaning up..." before exiting, instead of the default abrupt termination.
5. Use `mkfifo` to create a named pipe, and from two separate terminals, send a message from one to the other.
6. Research (optional, advanced): read about `mmap` usage in SQLite or Redis and write 2-3 sentences on why it helps performance.

✅ Done? Move to `12-Debugging`.
