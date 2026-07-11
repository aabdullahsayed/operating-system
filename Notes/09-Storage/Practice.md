# Practice — Storage

1. Check your filesystem type: `df -Th` — identify what filesystem your root `/` uses.
2. Check inode usage: `df -i` — compare with `df -h`. Are they proportionally similar or very different? Why might that be?
3. Create a file, note its inode: `touch test.txt && ls -i test.txt`. Rename it (`mv test.txt renamed.txt`) — confirm the inode number stays the same.
4. Create a hard link and a symlink to the same file, inspect with `ls -li` (note the link count column), then delete the original file — observe that the hard link still has the data, but the symlink is now broken.
5. Read your disk's current I/O scheduler: `cat /sys/block/sda/queue/scheduler` (adjust device name via `lsblk`).
6. Research: look up "why do databases use write-ahead logs" and write 2-3 sentences connecting it to sequential vs random I/O performance.

✅ Done? Move to `10-Networking-and-OS`.
