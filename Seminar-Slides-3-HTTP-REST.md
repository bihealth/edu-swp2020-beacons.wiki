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

---

### Network Programming (1)

Our operating system gives us **sockets**, important properties:

- server vs. client
- address (IP) and port
    - ports <1024 are "system ports"
    - non-root users can only open server ports >1024
- (TCP vs UDP; HTTP uses TCP)

---

### Network Programming (2)


For HTTP(S):

- server listens on an **address**(`127.0.0.1` == localhost, `0.0.0.0` == everywhere)
- server listens on port (HTTP: 80, HTTPS: 443)
    - commonly used high ports: 8080, 8443
- server responds to TCP protocol for HTTP(S)

---

### Server Sockets in Python

*You'll not use this directly but rather use a library.*

**Server**

```python
import socket
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as serversocket:
    serversocket.bind(("127.0.0.1", 8080))
    serversocket.listen(5)  # refuse after 5 unhandled
    conn, addr = serversocket.accept()
    with conn:
        print("Connected by", addr)
        while True:
            data = conn.recv(1024)
            if not data: break
            conn.sendall(data)
```

---

### Client Sockets in Python

**Client**

```python
import socket
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect(("127.0.0.1", 8080))  # to 8080, *from a random high port*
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

---

### The HTTP Protocol

- [Mozilla has this wonderful documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- Roughly, the protocol is as follows:
    1. Open TCP connection to port (80/443)
    2. Send request
    3. Receive response
- Both request and response have **header** and a **body**.
    - (your browser can display the ones it uses to you)

---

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

NB: the status code (1xx: infor, 2xx: success, 3xx: redirection, 4xx: client error, 5xx: server error).

---

### HTTP actions (GET vs. POST)

- HTTP knows severall actions
- The web primarily uses GET and POST
    - GET: "type an address into your browser" (no body)
    - POST: "form submission" (has body)
- REST APIs commonly use:
    - GET: read
    - POST: create
    - PUT: update/replace
    - PATCH: update/modify
    - DELETE: remove

---

## RPC - Remote Procedure Calls

*Here is all you need to know for now, Wikipedia has more.*

- There are many protocols that allow procedure/function calls over the network.
- One important distinction whether they are state**ful** or state**less**.
    - "state" refers to data within a given session
    - if the session is broken (networks fail!), state might be lost (depending on the protocol) or the application might go into undefined state (even worse, think banks/medical devices)
- HTTP is stateless, REST is stateless
    - there can be state in memory, databases, files, ... on both client and server
    - the protocol has no state (just header + body)
    - stateful sessions can be implemented **on top** of HTTP/REST

---

## REST - Represential State Transfer

*Some resources: [[1]](https://www.restapitutorial.com/), [[2]](https://realpython.com/api-integration-in-python/), [[3]](https://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)*

---

### RESTful APIs

- See it in action? [GitHub API for users](https://api.github.com/users/holtgrewe)
- URLs provide access to actions on objects, on a fictional site:
    - `GET /users/` -- list users
    - `GET /users/:name/` -- get specific user
    - `POST /users/` -- create user, data in body
    - `DELETE /users/:name/` -- delete user
    - `PUT /users/:name/` -- replace user info
    - `PATCH /users/:name` -- update user info

---

### Reminder: Pipenv Setup

```bash
host:~$ sudo pip install pipenv
host:~$ mkdir rest
host:~$ cd rest
host:rest$ pipenv --python python3
host:rest$ pipenv shell
(rest) host:rest$ pipenv install flask requests
(rest) host:rest$ python -c 'import requests, flask'
```

---

### Example REST Client in Python

```python
import json
import requests

try:
    r = requests.get("https://api.github.com/users/holtgrewe")
    r.raise_for_status()
except requests.exceptions.HTTPError as err:
    raise SystemExit(err)

print(json.dumps(r.json(), indent="  "))
```

---

### Example REST Server in Python

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/hello/<username>/", methods=["GET"])
def greet(username):
    return jsonify({"message": "Hello %s" % username})

if __name__ == "__main__":
    app.run(debug=True)
```

```bash
host:~$ python server.py
```

- NB: the number of web and REST libraries in Python is high
- two popular web frameworks are Flask/Django
    - Flask (pretty minimal, easy to start but hard to use in larger projects)
    - Django (comprehensive, learning curve a bit steeper)
