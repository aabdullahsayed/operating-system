# NTFS (Windows File System)

## What is it?
NTFS (New Technology File System) is Windows' primary file system since Windows NT — used on virtually every Windows machine and often on external drives shared between Windows/Linux/Mac.

## Why care?
If you dual-boot, use WSL (which accesses your Windows `C:\` drive as `/mnt/c`), or work with cross-platform file sharing, understanding NTFS quirks avoids permission and performance headaches.

## Key features
- **Journaling** (via `$LogFile`) for crash recovery, similar in spirit to ext4.
- **ACLs (Access Control Lists)**: much more granular permission model than Unix's simple owner/group/other — can grant specific permissions to specific users/groups per file.
- **Alternate Data Streams**: a file can have hidden additional data streams attached (used by Windows for metadata like "downloaded from the internet" flags).
- **Large file support**: theoretical max file size ~16TB (ReFS, its newer sibling, goes further).
- **Compression & Encryption**: built-in per-file/folder compression and EFS (Encrypting File System) support.

## NTFS on Linux (WSL/dual-boot)
```bash
# Inside WSL, your Windows C: drive:
ls /mnt/c/Users/

# Linux can read/write NTFS via the ntfs-3g driver
sudo apt install ntfs-3g
sudo mount -t ntfs-3g /dev/sdb1 /mnt/windows
```
**Known pain point**: file permission bits (chmod) don't map cleanly onto NTFS's ACL model — this is why file permissions can behave oddly when accessing NTFS drives from Linux.

## Performance note (WSL2 specific)
Accessing Windows files (`/mnt/c/...`) from inside WSL2 is noticeably **slower** than accessing native Linux filesystem paths (`~/projects`), because it crosses the Windows↔Linux filesystem boundary. **Best practice**: keep your actual project code inside the WSL2 Linux filesystem, not on `/mnt/c/`, for best performance.

## Practical example
If your `npm install` or `git status` feels slow inside WSL, check whether your project lives under `/mnt/c/...` — moving it to `~/projects` inside the native Linux filesystem often gives a dramatic speedup.
