---
marp: true
---

# HTTP & REST

---

## Overview

- Networking and Network Programming
- HTTP - Hypertext Transfer Protocol
- RPC - Remote Procedure Calls
- REST - Represential State Transfer

---

## Networking and Network Programming

*To cut a long story short (cf. [Wikipedia: Internet Protocol Suite](https://en.wikipedia.org/wiki/Internet_protocol_suite))*

---

### Network Layers

Classically, there are five network layers:

1. Physical - **copper/fiber**
2. Data Link - **ethernet** (some special, many outdated)
3. Network (aka Internet) - **IP** (internet protocol)
4. Transport - **TCP** (transmission control protocol), UDP (user datagram protocol)
5. Application (OSI model: 5. session, 6. presentation, 7. application) - **HTTP**, SSH, too many to mention (`/etc/services`)
    - HTTP: no session, presentation = text, application = HTTP
    - HTTPS: session = SSL, presentation = text, application = HTTP

### Network Programming

Our operating system gives us **sockets**, important properties:

- server vs. client
- address (IP) and port
- (TCP vs UDP; HTTP uses TCP)

For HTTP(S):

- server listens on an **address**(`127.0.0.1` == localhost, `0.0.0.0` == everywhere)
- server listens on port (HTTP: 80, HTTPS: 443)
- server responds to TCP protocol for HTTP(S)

### Sockets in Python

*You'll not use this directly but rather use a library.*

**Server**

```python
import socket
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as serversocket:
    serversocket.bind(("127.0.0.1", 80))
    serversocket.listen(5)  # refuse after 5 unhandled
    conn, addr = s.accept()
    with conn:
        print("Connected by", addr)
        while True:
            data = conn.recv(1024)
            if not data: break
            conn.sendall(data)
```

**Client**

```python
import socket
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect(("127.0.0.1", 80))
    s.sendall(b"Hello, world")
    data = s.recv(1024)
print("Received", repr(data))
```

---