# journalctl

## What is it?
`journalctl` queries **systemd's journal** — the centralized logging system used by most modern Linux distros — covering kernel messages, service logs, and boot logs all in one place.

## Why care?
Any service managed by `systemd` (most production Linux services) logs here by default. It's usually your first stop when a service won't start or crashed.

## Common usage
```bash
journalctl -u myservice              # logs for a specific systemd service
journalctl -u myservice -f             # follow (live tail) that service's logs
journalctl -u myservice --since today    # logs from today only
journalctl -u myservice -n 50              # last 50 lines
journalctl -p err                            # only error-level and above, system-wide
journalctl -k                                  # kernel messages only (like dmesg)
journalctl --since "2026-07-10 10:00" --until "2026-07-10 11:00"   # time range
```

## Investigating a failed service
```bash
systemctl status myservice           # quick status + last few log lines
journalctl -u myservice -n 100 --no-pager    # full recent logs, no interactive pager
```

## Disk usage of the journal (it can grow large!)
```bash
journalctl --disk-usage
sudo journalctl --vacuum-size=500M     # trim journal to 500MB
sudo journalctl --vacuum-time=7d         # keep only last 7 days
```

## Practical example
Your systemd-managed API service won't start after deployment:
```bash
systemctl status myapi
journalctl -u myapi -n 50 --no-pager
```
This almost always shows the exact startup error (missing env var, port conflict, permission issue) within the first few lines.
