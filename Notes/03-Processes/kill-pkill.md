# kill & pkill

## What is it?
Commands to send **signals** to a running process — most commonly, to stop it.

## Why care?
Frozen app? Zombie process hogging a port? You need to know how to terminate it cleanly (or forcefully when needed).

## kill — by PID
```bash
kill 1234           # sends SIGTERM (polite "please stop")
kill -9 1234          # sends SIGKILL (force kill, no cleanup — last resort)
kill -l                # list all signal names
```

## Important signals
| Signal | Number | Meaning |
|---|---|---|
| SIGTERM | 15 | "please exit gracefully" (default) |
| SIGKILL | 9 | force kill, cannot be caught/ignored |
| SIGINT | 2 | what `Ctrl+C` sends |
| SIGSTOP | 19 | pause the process |
| SIGCONT | 18 | resume a paused process |

**Always try SIGTERM (plain `kill`) first** — it lets the app close files, flush logs, disconnect cleanly. Only use `-9` if it's truly stuck.

## pkill / killall — by name
```bash
pkill node             # kill all processes named "node"
pkill -9 -f "app.js"    # force kill any process whose command line matches "app.js"
killall chrome           # kill all "chrome" processes
```

## Finding what's using a port (common real scenario)
```bash
lsof -i :3000            # what's running on port 3000?
kill -9 $(lsof -t -i:3000)   # kill it
```

## Practical example
Port 3000 already in use when starting your dev server?
```bash
lsof -i :3000
kill -9 <PID>
npm run dev
```
