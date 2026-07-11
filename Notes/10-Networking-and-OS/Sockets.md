# Sockets

## What is it?
A **socket** is the OS-level endpoint for network communication — the abstraction your code uses to send/receive data over a network, wrapping up an IP address + port + protocol into a single handle.

## Why care?
Every HTTP request, database connection, and gRPC call ultimately goes through sockets. Understanding this layer demystifies connection errors, timeouts, and "too many open files" issues.

## The socket lifecycle (server side, TCP)
```
socket() → bind() → listen() → accept() → read()/write() → close()
```
1. `socket()` — create a socket (like opening a file descriptor for networking)
2. `bind()` — attach it to a local IP + port
3. `listen()` — start accepting incoming connections
4. `accept()` — blocks until a client connects, returns a NEW socket for that specific connection
5. `read()`/`write()` — exchange data
6. `close()` — release the socket

## Client side
```
socket() → connect() → read()/write() → close()
```

## Python example (minimal TCP server)
```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(("0.0.0.0", 8080))
server.listen(5)
print("Listening on port 8080...")

conn, addr = server.accept()   # blocks until a client connects
print(f"Connected by {addr}")
data = conn.recv(1024)
conn.sendall(b"Hello, client!")
conn.close()
```

## Sockets ARE file descriptors (on Linux)
On Linux, sockets are treated as file descriptors — this is why `lsof` (list open files) also shows open network connections, and why hitting the OS's max-open-files limit can happen from too many simultaneous connections, not just too many actual files.
```bash
ulimit -n              # current max open file descriptors (includes sockets) per process
lsof -i -P -n | head    # show open network connections
```

## Practical example
"Too many open files" error in a web server under load usually means sockets (connections) aren't being closed properly — a connection leak, not a literal file leak.
