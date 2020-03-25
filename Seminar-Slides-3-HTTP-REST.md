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

To cut a long story short (cf. [Wikipedia: Internet Protocol Suite](https://en.wikipedia.org/wiki/Internet_protocol_suite))

- Classically, there are five network layers:

    1. Physical - **copper/fiber**
    2. Data Link - **ethernet** (some special, many outdated)
    3. Network (aka Internet) - **IP** (internet protocol)
    4. Transport - **TCP** (transmission control protocol), UDP (user datagram protocol)
    5. Application (OSI model: 5. session, 6. presentation, 7. application) - **HTTP**, SSH, too many to mention (`/etc/services`)

- Our operating system gives us **sockets**, important properties:
    - server vs. client
    - ip and port
    - (TCP vs UDP; HTTP uses TCP)


---