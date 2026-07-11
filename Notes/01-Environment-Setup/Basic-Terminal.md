# Basic Terminal Survival Kit

## What is it?
The terminal (shell) is a text interface to talk to the OS directly. `bash` and `zsh` are the most common shells.

## Why care?
Almost everything an SDE does day-to-day — git, docker, ssh, deployments, debugging servers — happens in a terminal. GUI file managers won't save you on a remote server.

## Must-know commands
```bash
pwd                 # print working directory
ls -la               # list files (all, long format)
cd path/to/dir       # change directory
cd ..                # go up one level
cd ~                 # go home
mkdir myfolder       # make directory
touch file.txt       # create empty file
cat file.txt         # print file contents
rm file.txt          # delete file
rm -rf folder/       # delete folder recursively (DANGEROUS — no undo)
cp a.txt b.txt       # copy
mv a.txt b.txt       # move/rename
clear                # clear screen
history              # past commands
man ls               # manual page for any command
```

## Keyboard shortcuts that save your life
| Shortcut | Action |
|---|---|
| `Ctrl+C` | kill current command |
| `Ctrl+D` | exit shell |
| `Ctrl+R` | search command history |
| `Ctrl+L` | clear screen |
| `Tab` | autocomplete |
| `↑ / ↓` | previous/next command |
| `Ctrl+A / Ctrl+E` | jump to start/end of line |

## Chaining commands
```bash
cmd1 && cmd2     # run cmd2 only if cmd1 succeeds
cmd1 ; cmd2      # run both regardless
cmd1 | cmd2      # pipe output of cmd1 into cmd2
cmd > file.txt   # redirect output to file (overwrite)
cmd >> file.txt  # redirect output to file (append)
```

## Practice
Try building one command using a pipe: `ls -la | grep ".md"` — this lists files and filters only `.md` files.
