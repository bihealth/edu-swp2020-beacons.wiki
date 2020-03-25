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
    - ports <1024 are "system ports"
    - non-root users can only open server ports >1024
- (TCP vs UDP; HTTP uses TCP)

For HTTP(S):

- server listens on an **address**(`127.0.0.1` == localhost, `0.0.0.0` == everywhere)
- server listens on port (HTTP: 80, HTTPS: 443)
    - commonly used high ports: 8080, 8443
- server responds to TCP protocol for HTTP(S)

### Server Sockets in Python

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

### Client Sockets in Python

**Client**

```python
import socket
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect(("127.0.0.1", 80))  # to 80, *from a random high port*
    s.sendall(b"Hello, world")
    data = s.recv(1024)
print("Received", repr(data))
```

---

## HTTP - Hypertext Transfer Protocol

*Here: the short story, [Wikipedia](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) has more.*

---

### URL - Uniform Resource Identifier

**Full example**

```
            userinfo          host        port
        ┌───────┴───────┐ ┌────┴────────┐ ┌┴┐
 http://john.doe:password@www.example.com:123/forum/questions/?a=b&c=d#top
 └─┬─┘ └───────────┬────────────────────────┘└─┬─────────────┘└─┬────┘└┬─┘
 scheme         authority                      path            query   fragment
```


**Shorter example**

```
http://example.com/some/path?query=value&b=c
```

- By default: no user/password, port is 80 for HTTP (443 for HTTPS), fragment is empty (query would also be empty).
- NB: user and password used for HTTP Auth Basic, most of the web uses cookies via HTTP headers.

### The HTTP Protocol

- [Mozilla has this wonderful documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- Roughly, the protocol is as follows:
    1. Open TCP connection to port (80/443)
    2. Send request
    3. Receive response

### Example HTTP Session

NB: use "\r\n" in request, not plain "\n"

```
host:~$ nc -C example.com 80
> GET / HTTP/1.1
> Host: example.com
> 
> 
< HTTP/1.1 200 OK
< Age: 459715
< Cache-Control: max-age=604800
< Content-Type: text/html; charset=UTF-8
< Date: Wed, 25 Mar 2020 06:28:50 GMT
< [... redacted ...]
< 
< <!doctype html>
< <html>
< <head>
<     <title>Example Domain</title>
< [... redacted ...]
```

---