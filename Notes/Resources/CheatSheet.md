# Master Command Cheat Sheet

Quick reference for the commands used throughout this repo.

## Navigation & Files
```bash
pwd; ls -la; cd path; mkdir -p a/b/c
cat file; less file; tail -f file.log
grep -r "pattern" dir/
```

## Permissions
```bash
chmod +x script.sh
chmod 755 file
chown user:group file
```

## Processes
```bash
ps aux | grep name
top / htop
kill <pid>       # SIGTERM
kill -9 <pid>     # SIGKILL
pkill -f "pattern"
jobs; fg; bg; nohup cmd &
```

## Memory & CPU
```bash
free -h
uptime
mpstat 1
ps aux --sort=-%mem | head
```

## Disk & Storage
```bash
df -h; df -i
du -sh dir/
ncdu /
iostat -x 1
```

## Networking
```bash
ss -tulpn
lsof -i :PORT
kill -9 $(lsof -t -i:PORT)
curl -I https://example.com
```

## Debugging
```bash
strace -e trace=open,openat ./app
lsof -p <pid>
gdb ./program
journalctl -u service -f
dmesg -T | grep -i "killed process"
```

## Performance
```bash
time ./program
ab -n 1000 -c 50 http://localhost/
wrk -t4 -c100 -d30s http://localhost/
```

## Git (bonus, always useful alongside these)
```bash
git status; git diff; git log --oneline
git add .; git commit -m "message"
```

## Docker (bonus, connects to 14-SDE-Use-Cases)
```bash
docker ps
docker logs -f <container>
docker exec -it <container> bash
docker system df; docker system prune
```
