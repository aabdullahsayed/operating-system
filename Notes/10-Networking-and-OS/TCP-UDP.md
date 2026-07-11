# TCP vs UDP

## What is it?
Two core transport-layer protocols. **TCP** is connection-oriented and reliable; **UDP** is connectionless and fast but unreliable.

## Why care?
Choosing between them is a real architectural decision: HTTP/database connections need TCP's reliability; video calls/gaming/DNS often use UDP for speed. Frequently asked in interviews.

## TCP (Transmission Control Protocol)
- **Connection-oriented**: requires a handshake before data flows (the "3-way handshake": SYN → SYN-ACK → ACK).
- **Reliable**: guarantees delivery and correct order — lost packets are retransmitted.
- **Flow/congestion control**: adjusts sending rate based on network conditions.
- **Slower** due to all this overhead.
- Used by: HTTP/HTTPS, databases, SSH, email (SMTP) — anything where correctness matters more than raw speed.

## UDP (User Datagram Protocol)
- **Connectionless**: just fire packets, no handshake.
- **Unreliable**: no guarantee of delivery, order, or duplicate protection — the application must handle these if needed.
- **Fast**: minimal overhead.
- Used by: DNS lookups, video/voice calls, live streaming, online gaming — where a dropped/late packet is better ignored than retransmitted (you don't want a 2-second-old video frame delivered late).

## The 3-way handshake (TCP connection setup)
```
Client → SYN        → Server   (I want to connect)
Client ← SYN-ACK     ← Server   (OK, acknowledged)
Client → ACK         → Server   (Confirmed, let's talk)
```
This is why TCP connections have noticeable setup latency compared to UDP — relevant when optimizing for high-throughput, low-latency systems (this is part of why HTTP/3 moved to QUIC, which is built on UDP, to reduce handshake overhead).

## Quick comparison
| | TCP | UDP |
|---|---|---|
| Connection | Yes (handshake) | No |
| Reliability | Guaranteed delivery + order | Best-effort, no guarantee |
| Speed | Slower (overhead) | Faster |
| Use case | Web, DB, file transfer | DNS, video calls, gaming |

## Practical example
A video call app uses UDP for the actual audio/video stream (a dropped frame just causes brief glitch, not a big deal) but often uses TCP or a reliable signaling layer for call setup/connection negotiation, where correctness matters.
