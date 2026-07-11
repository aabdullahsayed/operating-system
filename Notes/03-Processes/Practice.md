# Practice — Processes

1. Open two terminals. In one, run `sleep 300 &` (runs in background for 5 min).
2. In the other terminal, find it: `ps aux | grep sleep`.
3. Note its PID, then kill it: `kill <PID>`. Confirm with `ps aux | grep sleep` again.
4. Start a job and detach with tmux: `tmux new -s test`, run `top`, detach with `Ctrl+B D`, reattach with `tmux attach -t test`.
5. Compile and run `C-Process-Example.md`'s code. Change `execlp("ls", ...)` to run `"pwd"` instead, and observe the output.
6. Investigate zombie processes: run `ps aux | awk '$8=="Z"'` on your machine (you likely have none — that's healthy!).
7. Bonus: write a 3-line Python script using `subprocess.run(["echo", "hello"])` — mentally map it to fork/exec/wait.

✅ Done? Move to `04-Threads`.
