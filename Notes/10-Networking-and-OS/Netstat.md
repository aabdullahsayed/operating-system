# netstat

## What is it?
A classic command-line tool to display active network connections, listening ports, and routing tables. **Note**: it's considered legacy/deprecated on many modern Linux systems in favor of `ss` (see `ss.md`), but still widely used and worth knowing.

## Why care?
"What's connected to my server right now?" "Is my app actually listening on the port I think it is?" — netstat (or its replacement `ss`) answers this instantly.

## Install (if missing)
```bash
sudo apt install net-tools
```

## Common usage
```bash
netstat -tulpn
```
- `-t` = TCP
- `-u` = UDP
- `-l` = listening sockets only
- `-p` = show the process (PID/name) using each socket
- `-n` = show numeric addresses/ports (don't resolve hostnames — faster)

## Reading the output
```
Proto Recv-Q Send-Q Local Address    Foreign Address   State       PID/Program
tcp        0      0 0.0.0.0:3000     0.0.0.0:*         LISTEN      1234/node
tcp        0      0 10.0.0.5:443     52.1.2.3:51022     ESTABLISHED 5678/nginx
```
- `LISTEN`: waiting for incoming connections (a server)
- `ESTABLISHED`: an active, ongoing connection
- `TIME_WAIT`: connection closed, waiting to ensure delayed packets are handled (normal, temporary)

## Other useful flags
```bash
netstat -r          # routing table
netstat -s          # per-protocol summary statistics (packets sent/received/errors)
```

## Practical example
Debugging "connection refused" errors? `netstat -tulpn | grep <port>` tells you instantly whether anything is actually listening on that port at all.
