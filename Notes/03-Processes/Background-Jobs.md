# Background Jobs

## What is it?
Running a command **without blocking your terminal**, so you can keep working while it runs.

## Why care?
You'll often need to start a server, run a long script, or leave something running while doing other tasks in the same terminal session.

## Basics
```bash
long_running_script.sh &      # & runs it in the background immediately
jobs                            # list background jobs in this shell
fg                              # bring most recent background job to foreground
fg %1                           # bring job 1 to foreground
bg %1                           # resume a stopped job in background
Ctrl+Z                          # suspend (pause) the current foreground job
```

## Keeping jobs alive after you close the terminal
Normally, closing your terminal/SSH session kills background jobs. Use `nohup` or `disown`:
```bash
nohup long_script.sh &          # "no hangup" — survives terminal close, logs to nohup.out
disown -h %1                    # detach job 1 from the shell
```

## Better tool: tmux
For anything real, use `tmux` — a session manager that survives disconnects entirely.
```bash
tmux new -s mysession    # start a named session
# ... run your long command ...
# detach: Ctrl+B then D
tmux attach -t mysession  # reattach later, even after SSH reconnect
```

## Practical example
SSH'd into a remote server to run a data migration that takes 2 hours?
```bash
tmux new -s migration
python migrate.py
# Ctrl+B, D to detach — safe to close your laptop
# later: tmux attach -t migration to check progress
```
