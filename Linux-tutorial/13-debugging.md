# 13 · Detective Agency 🕵️ (Debugging)

## 🎬 Story
At 3 AM the phone rings: *"The website is down!"* Nova doesn't panic or guess randomly. She is a detective: gather clues, form a hypothesis, test one thing at a time, write down what she did.

---

## 📖 Concepts

### 1. Troubleshooting method (the detective's notebook)
1. **What exactly is broken?** (symptom, since when, who is affected)
2. **What changed?** (deploys, updates, config edits, disk filling up)
3. **Look at logs/metrics before touching anything.**
4. **Split the problem in half** (client or server? network or app? DNS or connection?).
5. **Change ONE thing, test, record it.**
6. **Fix the cause, not just the symptom.** Write a note for next time.

Walk up the layers for network trouble:
```
Link up? → IP address? → Gateway reachable? → Internet by IP? → DNS works? → Port open? → App answers?
```

### 2. ICMP ping
Sends a tiny "are you there?" (ICMP echo) and measures the round trip.
```bash
ping -c 4 192.168.1.1     # gateway
ping -c 4 1.1.1.1         # internet by IP
ping -c 4 example.com     # DNS + internet
```
Reading it: `time=` latency, `packet loss` percentage. Works by IP but not by name → **DNS problem**.
(A silent ping doesn't always mean down; firewalls often block ICMP.)

### 3. traceroute
Shows each router (hop) on the way; finds where delay/loss starts.
```bash
traceroute example.com        # or: tracepath example.com ; mtr example.com (live, best)
```
`* * *` = that hop didn't answer (often normal). Latency jump that stays high afterwards = trouble around that hop.

### 4. netstat / ss: who is listening, who is connected
`netstat` is old; **`ss`** is the modern replacement (same flags).
```bash
ss -tulpn          # t=tcp u=udp l=listening p=process n=numbers
ss -tn state established
ss -s              # summary
sudo lsof -i :80   # who is using port 80?
```
Typical findings: service not listening (crashed) · listening only on `127.0.0.1` (not reachable from outside) · port taken by another program.

### 5. Packet analysis
When logs aren't enough, watch the wire.
```bash
sudo tcpdump -i any -n icmp                    # only pings
sudo tcpdump -i any -n port 53                 # DNS questions/answers
sudo tcpdump -i any -n host 1.1.1.1 -c 20
sudo tcpdump -i any -w capture.pcap            # save for Wireshark
```
Wireshark (GUI) or `tshark` reads `.pcap` files. Look for: SYN with no SYN-ACK (blocked/closed), many retransmissions (loss), RST (refused).

### 6. Bonus detective tools
`curl -v http://host` (see HTTP conversation) · `strace -f -p PID` (what syscalls is it making?) · `journalctl -xe` · `dmesg -T | tail` · `lsof -p PID` · `top`/`iostat` for resource hogs.

---

## 🛠 Hands-on lab: three mini mysteries

**Case 1: DNS or network?**
```bash
ping -c 2 1.1.1.1 && echo "network OK"
ping -c 2 example.com && echo "DNS OK"
dig +short example.com
```
Break DNS on purpose (as a safe test): `dig @127.0.0.1 example.com` → no answer. You've just *seen* what a dead DNS looks like.

**Case 2: Who is on port 8080?**
```bash
python3 -m http.server 8080 &            # start a tiny web server
ss -tulpn | grep 8080                     # listening
curl -sI http://localhost:8080 | head -n 1
sudo lsof -i :8080
kill %1
curl -sI http://localhost:8080 || echo "connection refused: nothing listening"
```

**Case 3: Watch a handshake**
Terminal 1:
```bash
python3 -m http.server 8080 &
sudo tcpdump -i lo -n port 8080 -c 12
```
Terminal 2:
```bash
curl -s http://localhost:8080 > /dev/null
```
Find the `[S]` (SYN), `[S.]` (SYN-ACK), `[.]` (ACK) packets, which are the three-way handshake. Then `kill %1`.

**Case 4: syscalls**
```bash
strace -e trace=openat cat /etc/hostname 2>&1 | head
```

---

## 🧠 Cheat-sheet
| Symptom | First tool |
|---------|-----------|
| Can't reach anything | `ip addr`, `ip route`, ping gateway |
| Names don't resolve | `dig`, `/etc/resolv.conf` |
| Slow path | `mtr` / `traceroute` |
| Service unreachable | `ss -tulpn`, `systemctl status`, firewall |
| Mystery behaviour | `tcpdump`, `strace`, `journalctl` |

## 🎯 Challenge
A friend says "my app on port 5000 can't be reached from another machine." List 5 checks in order you'd run (service running? listening address? firewall? route? DNS?), with the exact command for each.
