# Practice — Networking and OS

1. Start a simple local server: `python3 -m http.server 8080`. In another terminal, find it: `ss -tulpn | grep 8080` and `lsof -i :8080`.
2. Kill it via `lsof -t -i:8080` piped into `kill -9`.
3. Write a minimal Python TCP client that connects to a public server and prints the response:
```python
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(("example.com", 80))
s.sendall(b"GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")
print(s.recv(4096).decode())
s.close()
```
4. Run `ss -tan state established` while the script runs (in a separate terminal, timed carefully) — try to catch the connection.
5. Explain in your own words: why does DNS use UDP but a database connection uses TCP?
6. Research: read about the TCP 3-way handshake and TIME_WAIT state — write 2-3 sentences on why TIME_WAIT exists.

✅ Done? Move to `11-System-Programming`.
