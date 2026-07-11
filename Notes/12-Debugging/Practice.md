# Practice — Debugging Tools

1. Run `strace -c ls` — look at the summary table of syscalls. Which syscall was called the most?
2. Run `strace -e trace=open,openat cat /etc/hostname` — find the line where it actually opens `/etc/hostname`.
3. Start a Python HTTP server (`python3 -m http.server 8080 &`), then use `lsof -i :8080` to confirm it's listed, then kill it via `lsof -t -i:8080`.
4. Write a tiny C program that dereferences a null pointer (guaranteed segfault), compile with `-g`, and use `gdb` + `backtrace` to find the exact crashing line.
5. If your system uses systemd: `journalctl -u ssh --no-pager -n 20` (or any active service) — read through real log entries.
6. Run `dmesg -T | tail -20` — see what recent kernel-level events have occurred on your machine.

✅ Done? Move to `13-Performance`.
