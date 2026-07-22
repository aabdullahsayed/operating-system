# 2.3 — Process Management

## Viewing processes

```bash
$ ps aux              # all running processes, full detail
$ ps aux | grep nginx   # find a specific process
$ top                    # live, auto-refreshing process viewer (q to quit)
$ htop                    # nicer version of top (install with apt)
$ pgrep nginx               # print PIDs of matching processes
```

Key `ps aux` columns: `USER`, `PID`, `%CPU`, `%MEM`, `STAT` (process
state), `COMMAND`.

## Foreground vs background

```bash
$ long_task.sh &        # run in background, get shell back immediately
$ jobs                    # list background jobs of this shell
$ fg %1                    # bring job 1 back to foreground
$ bg %1                     # resume a stopped job in the background
```

Ctrl+Z suspends the current foreground process (stops it, doesn't kill
it) — follow with `bg` to resume it in the background, or `fg` to bring
it back.

## Killing processes

```bash
$ kill 1234              # send SIGTERM (polite request to stop) to PID 1234
$ kill -9 1234             # send SIGKILL (force kill, cannot be ignored)
$ killall firefox            # kill all processes matching a name
$ pkill -f "python script"     # kill by matching command line text
```

| Signal | Number | Meaning |
|---|---|---|
| SIGHUP | 1 | terminal hung up / reload config |
| SIGINT | 2 | interrupt (what Ctrl+C sends) |
| SIGTERM | 15 | polite "please terminate" (default for `kill`) |
| SIGKILL | 9 | force kill immediately, cannot be caught or ignored |

Always try `SIGTERM` (plain `kill`) first — it lets the process clean up
(close files, save state). `-9` is a last resort.

## Running things that outlive your session

```bash
$ nohup long_task.sh &          # ignore SIGHUP, survives terminal close
$ disown                          # detach a job from the current shell
$ screen -S mysession               # start a detachable terminal session
$ tmux new -s mysession               # modern alternative to screen
```

Inside `tmux`: detach with `Ctrl+B` then `D`. Reattach later with
`tmux attach -t mysession`.

## Process priority

```bash
$ nice -n 10 long_task.sh        # start with lower priority (higher = nicer to others)
$ renice -n 5 -p 1234              # change priority of a running process
```

## Try It Yourself

- [ ] Run `sleep 300 &` to start a background job
- [ ] Run `jobs` to confirm it's running
- [ ] Find its PID with `ps aux | grep sleep`
- [ ] Kill it with `kill <PID>`
- [ ] Start another `sleep 300`, this time in the foreground, then press
      Ctrl+Z to suspend it, then `bg` to resume it in the background
- [ ] Try `top` (or `htop`) and identify the process using the most CPU

## Quiz

**Q1. What's the difference between `kill` and `kill -9`?**

<details>
<summary>Show answer</summary>
Plain `kill` sends SIGTERM, a polite request the process can catch and
handle (e.g. save data before exiting). `kill -9` sends SIGKILL, which
terminates the process immediately and cannot be intercepted or ignored
— use it only when SIGTERM doesn't work.
</details>

**Q2. What does `nohup` protect a process from?**

<details>
<summary>Show answer</summary>
It makes the process ignore SIGHUP, the signal normally sent to child
processes when their controlling terminal closes — so the process keeps
running after you log out or close the terminal.
</details>

**Q3. What's the difference between suspending a job (Ctrl+Z) and killing it?**

<details>
<summary>Show answer</summary>
Ctrl+Z sends SIGTSTP, pausing the process in place (it stays in memory,
can be resumed later with `fg`/`bg`). Killing it terminates the process
entirely — it cannot be resumed.
</details>

---
Next: `04-users-and-groups.md`
