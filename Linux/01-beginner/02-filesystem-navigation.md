# 1.2 — Filesystem Navigation

## The Linux filesystem tree

Unlike Windows (`C:\`, `D:\`), Linux has **one** unified tree starting at
`/` (the root). Everything — disks, USB drives, network shares — gets
mounted somewhere inside this single tree.

```
/
├── bin      → essential command binaries
├── boot     → bootloader files, kernel
├── dev      → device files (disks, terminals...)
├── etc      → system-wide configuration files
├── home     → personal folders for each user (/home/you)
├── lib      → shared libraries
├── proc     → virtual filesystem: live kernel/process info
├── root     → home folder for the root user
├── tmp      → temporary files, cleared on reboot
├── usr      → user-installed programs and data
└── var      → variable data: logs, caches, mail
```

## Key navigation commands

```bash
$ pwd              # print working directory (where am I?)
$ ls                # list files in current directory
$ ls -l             # long format: permissions, size, owner, date
$ ls -la            # long format + hidden files (dotfiles)
$ cd /path/to/dir   # change directory
$ cd ~              # go to your home directory
$ cd ..             # go up one level
$ cd -              # go back to the previous directory
```

## Absolute vs relative paths

- **Absolute path**: starts with `/`, always means the same thing no
  matter where you are. Example: `/home/alice/notes.txt`
- **Relative path**: relative to your current directory. Example:
  `notes.txt` or `../notes.txt` (one level up, then notes.txt)

## Useful shortcuts

| Symbol | Meaning |
|---|---|
| `~` | your home directory |
| `.` | current directory |
| `..` | parent directory |
| `-` | previous directory (with `cd`) |
| `/` | root directory |

## Finding things

```bash
$ find /etc -name "*.conf"        # find files by name pattern
$ find / -type d -name "log"      # find directories named "log"
$ locate nginx.conf                # fast search using a pre-built index
$ which python3                    # show the path to a command's binary
$ whereis bash                     # show binary, source, and man page paths
```

## Try It Yourself

- [ ] Run `pwd`, then `cd /`, then `pwd` again — confirm you're at root
- [ ] Run `ls -la /` and identify three directories from the table above
- [ ] Run `cd /etc`, then `cd ..`, then `pwd` — predict the output before running
- [ ] Run `cd ~` then `cd -` twice in a row and watch what happens
- [ ] Use `find /etc -name "*.conf"` and count how many results you get

## Quiz

**Q1. What does `cd -` do?**

<details>
<summary>Show answer</summary>
It switches you back to the previous directory you were in before your
last `cd` command — like a "back button" for the shell.
</details>

**Q2. Is `notes.txt` an absolute or relative path? What about `/home/alice/notes.txt`?**

<details>
<summary>Show answer</summary>
`notes.txt` is relative (depends on current directory). `/home/alice/notes.txt`
is absolute (starts with `/`, unambiguous from anywhere).
</details>

**Q3. Which directory holds system-wide configuration files?**

<details>
<summary>Show answer</summary>
`/etc`
</details>

---
Next: `03-file-operations.md`
