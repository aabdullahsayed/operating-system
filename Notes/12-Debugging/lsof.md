# lsof (List Open Files)

## What is it?
`lsof` lists all files currently opened by processes — and remember, on Linux, **sockets, pipes, and devices are all "files" too** — so this is a powerful tool for seeing what a process is connected to.

## Why care?
"What's using port 3000?" "What process has this file locked?" "Why can't I unmount this disk?" — `lsof` answers all of these.

## Common usage
```bash
lsof -i :3000                    # what's using port 3000
lsof -i tcp                       # all TCP connections
lsof -u username                   # all files opened by a specific user
lsof -p 1234                        # all files opened by PID 1234
lsof /var/log/syslog                  # what process(es) have this specific file open
lsof +D /home/user/project              # all open files under a directory
```

## Reading the output
```
COMMAND   PID  USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node     1234 alice   12u  IPv4  98765      0t0  TCP  *:3000 (LISTEN)
```
- `FD`: file descriptor number (and mode: `r`=read, `w`=write, `u`=read+write)
- `TYPE`: `REG` (regular file), `DIR`, `IPv4`/`IPv6` (socket), `CHR` (device)

## Practical example 1: Kill whatever's blocking a port
```bash
kill -9 $(lsof -t -i:3000)
```

## Practical example 2: Can't unmount a USB drive
```bash
umount /media/usb
# umount: /media/usb: target is busy
lsof +D /media/usb        # find what process still has a file open there
kill <PID>                  # or close that program properly
umount /media/usb           # now it works
```

## Practical example 3: Debugging "too many open files"
```bash
lsof -p <pid> | wc -l        # count how many FDs a process has open
ulimit -n                       # compare against the limit
```
If a process's open FD count keeps growing over time and approaches `ulimit -n`, that's a file/socket leak — the process isn't closing connections properly.
