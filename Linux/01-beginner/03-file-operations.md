# 1.3 — File Operations

## Creating

```bash
$ touch myfile.txt          # create an empty file (or update its timestamp)
$ mkdir myfolder             # create a directory
$ mkdir -p a/b/c              # create nested directories in one go
```

## Copying, moving, renaming

```bash
$ cp source.txt dest.txt          # copy a file
$ cp -r folder1 folder2           # copy a directory recursively
$ mv old.txt new.txt              # rename (mv = move, no separate "rename")
$ mv file.txt /home/alice/        # move a file into a directory
```

## Deleting

```bash
$ rm file.txt          # delete a file
$ rm -r folder         # delete a directory and its contents
$ rm -rf folder         # force delete, no prompts — ⚠️ DANGEROUS, no undo
$ rmdir empty_folder    # delete only if the directory is empty
```

> ⚠️ **There is no Recycle Bin in the terminal.** `rm -rf` is permanent.
> Always double check your path before hitting enter, especially with
> wildcards. `rm -rf /` (or worse, `rm -rf /*`) can destroy a system.

## Wildcards (globbing)

```bash
$ ls *.txt          # all files ending in .txt
$ ls file?.txt       # file1.txt, fileA.txt, but not file10.txt
$ ls [ab]*.txt       # files starting with a or b
$ rm *.tmp           # delete all .tmp files in current dir
```

## Viewing size and disk usage

```bash
$ du -sh myfolder        # total size of a folder, human-readable
$ df -h                   # disk space per mounted filesystem
```

## Links

```bash
$ ln -s /path/to/target linkname     # symbolic (soft) link — like a shortcut
$ ln /path/to/target linkname        # hard link — points to the same data
```

A symlink is just a pointer to a path (breaks if the target moves). A
hard link points directly to the same data on disk (can't cross
filesystems, doesn't break if the original is renamed).

## Try It Yourself

- [ ] Create a folder called `playground` and `cd` into it
- [ ] Create three files: `a.txt`, `b.txt`, `report.log`
- [ ] Copy `a.txt` to `a_backup.txt`
- [ ] Use a wildcard to list only the `.txt` files
- [ ] Create a symlink called `shortcut` pointing to `report.log`
- [ ] Delete `b.txt`
- [ ] Run `du -sh .` to see the total size of your playground

<details>
<summary>Full solution</summary>

```bash
$ mkdir playground && cd playground
$ touch a.txt b.txt report.log
$ cp a.txt a_backup.txt
$ ls *.txt
$ ln -s report.log shortcut
$ rm b.txt
$ du -sh .
```
</details>

## Quiz

**Q1. What's the difference between `rm -r` and `rmdir`?**

<details>
<summary>Show answer</summary>
`rmdir` only removes a directory if it's empty. `rm -r` removes a
directory and everything inside it recursively, empty or not.
</details>

**Q2. What's the difference between a symbolic link and a hard link?**

<details>
<summary>Show answer</summary>
A symlink is a pointer to a path/filename — it breaks if the target is
deleted or moved, and can cross filesystems. A hard link points directly
to the same underlying data (inode) — it survives the original being
renamed, but can't cross filesystem boundaries.
</details>

**Q3. Why is `rm -rf` considered dangerous?**

<details>
<summary>Show answer</summary>
It force-deletes recursively without any confirmation prompt, and there
is no trash/recycle bin to recover from in the terminal — a typo in the
path can cause irreversible data loss.
</details>

---
Next: `04-permissions-and-ownership.md`
