# Inodes

## What is it?
An **inode** (index node) is a data structure that stores all metadata about a file — permissions, owner, size, timestamps, and pointers to where its actual data blocks live on disk. Critically: **the filename is NOT stored in the inode** — it's stored in a directory entry that maps a name to an inode number.

## Why care?
Explains why "disk full" errors can happen even when `df -h` shows free space (out of inodes, not out of bytes), why hard links work the way they do, and why renaming a file is instant regardless of file size.

## Structure (conceptually)
```
Directory entry: "myfile.txt" → inode #4823
Inode #4823: { permissions, owner, size, timestamps, pointers to data blocks }
Data blocks: [actual file content]
```

## Why renaming is instant
`mv oldname.txt newname.txt` on the same filesystem just updates the **directory entry** (the name→inode mapping) — it doesn't touch the inode or data blocks at all, so it's instant regardless of file size.

## Hard links vs Symbolic links
```bash
ln original.txt hardlink.txt        # hard link — points to the SAME inode
ln -s original.txt symlink.txt      # symlink — a new file containing a PATH to the original
```
- **Hard link**: literally another directory entry pointing to the same inode. Deleting the "original" doesn't delete the data — it's only freed when the **last** hard link (and inode reference count) reaches 0. Can't span filesystems or link directories.
- **Symlink**: a small separate file that just stores a path string. Breaks if the target is deleted/moved ("broken symlink"). Can span filesystems and link to directories.

## Checking inode usage
```bash
df -i                      # show inode usage per filesystem (not byte usage!)
ls -i myfile.txt             # show a file's inode number
stat myfile.txt               # show full inode metadata
```

## Practical example
A server hosting millions of tiny files (e.g., session cache files, log fragments) can run out of **inodes** while still showing plenty of free disk *space* in `df -h` — always check `df -i` too when debugging "no space left on device" errors.
