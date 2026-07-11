# File Permissions

## What is it?
Every file/folder has an **owner**, a **group**, and permission flags for **read (r), write (w), execute (x)** — for the owner, the group, and everyone else.

## Why care?
"Permission denied" is one of the most common Linux errors SDEs hit — deploy scripts failing, files not executable, servers refusing to read configs. You need to diagnose this fast.

## Reading `ls -l` output
```
-rwxr-xr--  1 alice devs  1024 Jul 10 10:00 deploy.sh
```
- `-` = file type (`-`=file, `d`=directory, `l`=symlink)
- `rwx` = owner (alice) can read/write/execute
- `r-x` = group (devs) can read/execute, not write
- `r--` = others can only read

## Changing permissions
```bash
chmod +x script.sh        # make executable
chmod 755 script.sh        # rwxr-xr-x (owner all, group/others read+execute)
chmod 644 file.txt         # rw-r--r-- (typical for regular files)
chmod -R 755 folder/       # apply recursively
```

### Numeric cheat sheet
| Number | Meaning |
|---|---|
| 7 | rwx (read+write+execute) |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |
| 0 | --- |

Order is always: **owner group others** → e.g. `750` = owner rwx, group r-x, others nothing.

## Changing ownership
```bash
sudo chown alice file.txt          # change owner
sudo chown alice:devs file.txt      # change owner and group
```

## Common real bug
Deploy script fails with `Permission denied`? Run:
```bash
chmod +x deploy.sh
./deploy.sh
```
