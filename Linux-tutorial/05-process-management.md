# 05 · Workers' Guild 👷 (Process Management)

## 🎬 Story
Every running program in Serverville is a **worker** with an ID badge (**PID**). Some work in front of the customers (**foreground**), some in the back room (**background**). Nova is the foreman: list the workers, ask them politely to stop (or not so politely), and decide who gets priority.

---

## 📖 Concepts

### 1. Foreground and background
```bash
sleep 300          # blocks your terminal (foreground)
# Ctrl+C = stop it     Ctrl+Z = pause it
sleep 300 &        # start in background right away
jobs               # list my background/paused jobs
fg %1              # bring job 1 to the front
bg %1              # resume paused job 1 in background
nohup cmd &        # keep running after you close the terminal
```

### 2. Listing and finding processes
```bash
ps aux                  # all processes, snapshot
ps -ef --forest         # tree view (who started whom)
pgrep -a sleep          # find by name
top / htop              # live view (q to quit)
pidof sshd
```
Columns to know: **PID**, **PPID** (parent), **%CPU**, **%MEM**, **STAT** (R run, S sleep, D disk wait, T stopped, Z zombie), **COMMAND**.

### 3. Signals and killing
A signal is a tap on the worker's shoulder.
| Signal | # | Meaning |
|--------|---|---------|
| SIGTERM | 15 | "Please finish up and stop" (default, polite) |
| SIGKILL | 9 | "Stop now", cannot be caught (last resort) |
| SIGHUP | 1 | "Reload your config" (many daemons) |
| SIGINT | 2 | Ctrl+C |
| SIGSTOP / SIGCONT | 19 / 18 | pause / resume |

```bash
kill PID              # sends 15
kill -9 PID           # sends 9
kill -STOP PID ; kill -CONT PID
pkill sleep           # by name
killall sleep
```
> Always try 15 first. `-9` skips cleanup (temp files, saved state).

### 4. Process priorities: nice
**Nice value** from -20 (greedy, high priority) to 19 (generous, low priority). Default 0. Only root can lower the number below 0.
```bash
nice -n 10 ./heavy-job.sh        # start nicely
renice -n 15 -p PID              # change a running one
```

### 5. Process forking
How are workers born? A parent calls **fork()** → makes a copy of itself (child with new PID). The child often calls **exec()** to turn into a different program.
- Your shell forks a child each time you run a command.
- If a parent dies first, init (PID 1) adopts the child ("orphan").
- If a child ends but the parent never collects its exit code, it stays as a **zombie** (Z). Harmless in small numbers, fix by fixing/restarting the parent.

---

## 🛠 Hands-on lab

```bash
sleep 500 &            # background worker 1
sleep 600 &            # worker 2
jobs
ps -ef --forest | grep -B1 "sleep"        # see parent = your bash
pgrep -a sleep
kill %1                # kill by job number
jobs
```
**Priority:**
```bash
nice -n 19 sh -c 'while :; do :; done' &   # greedy loop at lowest priority
top -p $!                                   # NI column shows 19  (q to quit)
kill $!
```
**Signals:**
```bash
sleep 1000 & P=$!
kill -STOP $P ; ps -o pid,stat,cmd -p $P    # T = stopped
kill -CONT $P ; ps -o pid,stat,cmd -p $P    # S again
kill -TERM $P ; sleep 1 ; ps -p $P || echo gone
```
**Watch fork:**
```bash
echo $$                         # your shell's PID
bash -c 'echo child=$$ parent=$PPID'
```

---

## 🧠 Cheat-sheet
| Want | Command |
|------|---------|
| Run in background | `cmd &` |
| See jobs | `jobs`, `fg`, `bg` |
| Find process | `ps aux \| grep x`, `pgrep -a x` |
| Polite stop / force stop | `kill PID` / `kill -9 PID` |
| Lower priority | `renice -n 10 -p PID` |
| Tree view | `ps -ef --forest`, `pstree` |

## 🎯 Challenge
Start three `sleep` processes, kill them all with one command, then run a CPU-burning loop at nice 19 and prove (with `top` or `ps -o ni`) that its nice value is 19.
