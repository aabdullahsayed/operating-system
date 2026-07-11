# strace

## What is it?
`strace` traces every **system call** a process makes — every file open, network call, memory allocation request to the kernel — in real time. It's like an X-ray for what a program is *actually* doing at the OS level.

## Why care?
When a program is doing something mysterious (hanging, failing to find a file, permission errors) and you have no other clues, `strace` shows you exactly what it's asking the OS to do — often reveals the answer instantly.

## Basic usage
```bash
strace ls                     # trace all syscalls made by `ls`
strace -f ./myprogram           # also trace child processes (forked)
strace -o trace.log ./app        # write output to a file instead of terminal
strace -p 1234                    # attach to an ALREADY RUNNING process by PID
```

## Filtering (the most useful part)
```bash
strace -e trace=open,openat ./app     # only show file-open related calls
strace -e trace=network ./app           # only show network syscalls
strace -e trace=file ./app                # only show file-related syscalls
strace -c ./app                             # summary: count + time per syscall type
```

## Reading the output
```
open("/etc/myapp.conf", O_RDONLY) = -1 ENOENT (No such file or directory)
```
This single line tells you: the app tried to open `/etc/myapp.conf`, and it doesn't exist. Config-not-found bugs are solved in seconds with `strace`.

## Practical example
Your app mysteriously can't find a file you're sure exists?
```bash
strace -e trace=open,openat ./myapp 2>&1 | grep -i "conf"
```
This shows you the **exact path** the app is looking for — often reveals it's checking a different directory than you assumed (e.g., relative path issue, or wrong working directory).

## Performance note
`strace` adds overhead (every syscall is intercepted) — don't leave it running on production under heavy load; use it for targeted debugging.
