# Storage File Systems — Overview

## What is it?
A file system is how the OS organizes, names, and retrieves data on a physical storage device (HDD/SSD) — translating "open /home/user/file.txt" into actual bytes on disk.

## Why care?
File system choice affects performance, reliability, and features (permissions, journaling, max file size) — relevant when configuring servers, containers, or debugging "disk full" / corruption issues.

## Key concepts
- **Block/Cluster**: the smallest unit of disk space the file system allocates (commonly 4KB) — even a 1-byte file uses a full block.
- **Inode**: metadata structure describing a file (see `Inode.md`) — permissions, owner, size, pointers to data blocks. The filename itself is separate, stored in a directory entry pointing to an inode.
- **Journaling**: the file system logs pending changes before committing them, so a crash mid-write can be recovered/rolled back instead of corrupting data.
- **Mounting**: attaching a file system (a disk, partition, or even a remote share) to a specific point in the directory tree.

## Common file systems
| File System | Used by | Notes |
|---|---|---|
| **ext4** | Linux (most common) | Journaling, mature, reliable |
| **NTFS** | Windows | Supports large files, permissions, journaling |
| **APFS** | macOS | Optimized for SSDs, snapshots |
| **XFS** | Linux (databases, large files) | High performance for large files |
| **FAT32/exFAT** | USB drives, cross-platform | Simple, no journaling, size limits (FAT32: 4GB max file) |

## Checking file systems on Linux
```bash
df -h              # disk usage per mounted filesystem
df -Th             # same, but shows filesystem TYPE
mount | grep " / " # what filesystem is your root mounted as
lsblk -f             # list block devices and their filesystem types
```

## Practical example
"Disk full" but `df -h` shows space free? You might have run out of **inodes** (each file needs one, regardless of size) — check with `df -i`.
