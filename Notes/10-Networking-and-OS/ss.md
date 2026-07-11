# ss (Socket Statistics)

## What is it?
`ss` is the **modern replacement for `netstat`**, built into the `iproute2` package — faster (reads directly from kernel data structures) and pre-installed on most modern Linux distros.

## Why care?
`netstat` is deprecated on many systems; `ss` is what you should reach for by default now. Same job, better performance, cleaner syntax.

## Common usage
```bash
ss -tulpn
```
Same flags as netstat conceptually:
- `-t` TCP, `-u` UDP, `-l` listening only, `-p` show process, `-n` numeric

## Useful variants
```bash
ss -tan                    # all TCP connections, numeric
ss -tan state established   # only established TCP connections
ss -tan state listening      # only listening sockets
ss -s                          # summary statistics
```

## Filtering by port
```bash
ss -tulpn | grep :3000        # what's using port 3000?
ss -tan '( dport = :443 or sport = :443 )'   # advanced filter syntax
```

## Practical example
Checking how many active connections your web server currently has open (useful for spotting connection leaks or unexpected load):
```bash
ss -tan state established | grep :8080 | wc -l
```

## netstat vs ss quick reference
| Task | netstat | ss |
|---|---|---|
| Listening ports | `netstat -tulpn` | `ss -tulpn` |
| Show process | `-p` | `-p` |
| Filter by state | (harder, needs grep) | `state established` built in |
| Speed on busy servers | Slower | Much faster |

**Recommendation**: use `ss` going forward; know `netstat` exists because you'll still see it in older docs/scripts.
