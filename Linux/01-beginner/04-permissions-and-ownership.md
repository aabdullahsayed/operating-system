# 1.4 — Permissions and Ownership

## Reading `ls -l` output

```bash
$ ls -l
→ -rwxr-xr-- 1 alice devs 4096 Jul 20 10:00 script.sh
```

Breaking down `-rwxr-xr--`:

```
-   rwx   r-x   r--
│    │     │     │
│    │     │     └── OTHERS: read only
│    │     └──────── GROUP: read + execute
│    └────────────── OWNER (alice): read + write + execute
└─────────────────── file type (- = file, d = directory, l = symlink)
```

Each triad is **r**ead, **w**rite, e**x**ecute, in that order. A `-`
means that permission is absent.

## Changing permissions: `chmod`

### Symbolic mode

```bash
$ chmod u+x script.sh        # add execute for the owner (user)
$ chmod g-w file.txt          # remove write for the group
$ chmod o=r file.txt          # set others to read-only exactly
$ chmod a+r file.txt          # add read for everyone (a = all)
```

### Numeric (octal) mode

Each permission has a value: read=4, write=2, execute=1. Add them per
triad.

| Number | Meaning |
|---|---|
| 7 | rwx (4+2+1) |
| 6 | rw- (4+2) |
| 5 | r-x (4+1) |
| 4 | r-- |
| 0 | --- |

```bash
$ chmod 755 script.sh    # owner: rwx, group: r-x, others: r-x
$ chmod 644 file.txt      # owner: rw-, group: r--, others: r--
$ chmod 600 secret.key     # owner: rw-, nobody else can even read it
```

## Changing ownership: `chown` / `chgrp`

```bash
# chown requires sudo unless you're root
$ sudo chown alice file.txt              # change owner
$ sudo chown alice:devs file.txt          # change owner AND group
$ sudo chgrp devs file.txt                # change group only
$ sudo chown -R alice:devs myfolder        # recursive, for a whole folder
```

## Special permission bits (advanced preview)

| Bit | Effect |
|---|---|
| **setuid** (`chmod u+s`) | run the file as its owner, not the caller |
| **setgid** (`chmod g+s`) | run as owner's group; on dirs, new files inherit the dir's group |
| **sticky bit** (`chmod +t`) | in a shared dir, only the file owner can delete their own files (used on `/tmp`) |

## Try It Yourself

- [ ] Create a file `secret.txt` and run `chmod 600 secret.txt`
- [ ] Run `ls -l secret.txt` and confirm only you can read/write it
- [ ] Create a script `hello.sh` containing `echo "hi"`, try running
      `./hello.sh` (it will fail), then `chmod +x hello.sh` and try again
- [ ] Run `chmod 755` vs `chmod 700` on a folder and explain the difference
      out loud to yourself (or write it down)

<details>
<summary>Solution for hello.sh</summary>

```bash
$ echo 'echo "hi"' > hello.sh
$ ./hello.sh
→ bash: ./hello.sh: Permission denied
$ chmod +x hello.sh
$ ./hello.sh
→ hi
```
</details>

## Quiz

**Q1. What does `chmod 644 file.txt` set the permissions to, in words?**

<details>
<summary>Show answer</summary>
Owner: read + write. Group: read only. Others: read only. No one gets
execute.
</details>

**Q2. Why would a file need the execute bit set even though it's a text file (like a shell script)?**

<details>
<summary>Show answer</summary>
Because Linux decides whether a file can be *run as a program* based on
the execute permission bit, not the file extension. A `.sh` file without
`+x` can be read/edited but not executed directly with `./script.sh`.
</details>

**Q3. What is the sticky bit commonly used for?**

<details>
<summary>Show answer</summary>
On shared, world-writable directories like `/tmp`, the sticky bit
ensures users can only delete or rename their own files, even though
everyone can write to the directory.
</details>

---
Next: `05-viewing-and-editing-files.md`
