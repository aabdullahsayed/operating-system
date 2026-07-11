# ext4 (Linux's default file system)

## What is it?
`ext4` (fourth extended filesystem) is the default, most widely used Linux file system — a journaling filesystem that's the evolution of ext2/ext3.

## Why care?
If you deploy on Linux servers (which is most cloud infrastructure), your data almost certainly sits on ext4 (or occasionally XFS). Understanding its behavior helps with performance tuning and disaster recovery.

## Key features
- **Journaling**: writes are logged before being committed, protecting against corruption on crash/power loss.
- **Large limits**: supports files up to 16TB, volumes up to 1EB (exabyte).
- **Extents**: instead of tracking every individual block, ext4 tracks contiguous ranges ("extents") — reduces fragmentation and speeds up large file handling vs older ext2/ext3.
- **Backward compatible**: an ext4 partition can be mounted as ext2/ext3 (with reduced features).

## Common commands
```bash
mkfs.ext4 /dev/sdb1          # format a partition as ext4 (DESTRUCTIVE — wipes data!)
tune2fs -l /dev/sda1          # show filesystem details/settings
fsck /dev/sda1                 # check and repair filesystem errors (unmount first!)
mount /dev/sdb1 /mnt/data      # mount it
df -hT                          # confirm filesystem type and usage
```

## Journaling modes
```bash
tune2fs -l /dev/sda1 | grep "Default mount options"
```
- `journal` (safest, slowest): logs both metadata AND data changes
- `ordered` (default): logs metadata only, but ensures data is written before its metadata is marked complete
- `writeback` (fastest, riskiest): logs metadata only, no ordering guarantee — data could be inconsistent after a crash

## Practical example
A server unexpectedly loses power mid-write. On reboot, ext4's journal replay (`fsck` runs automatically if needed) repairs filesystem metadata to a consistent state — you might still lose the in-flight write, but you won't get filesystem corruption.
