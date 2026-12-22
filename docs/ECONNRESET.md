# ECONNRESET: connection reset by peer (errno 54)

ECONNRESET means the remote end sent a reset segment, which tells the local stack to discard the connection at once, so whatever was in flight has an uncertain status.

## Numbers and names

BSD-family systems report it as 54, with the message "Connection reset by peer". Linux reports 104 under the same symbolic name. Python exposes it as ConnectionResetError, a subclass of OSError, so Python code can catch the class and never compare the number.

## Where a reset comes from

A reset is the peer's way of saying the socket is gone. A process that exited while data was still unread in its receive buffer causes one. So does a server that closes a connection with unread input, since the kernel sends a reset instead of a graceful close. Hitting a port with no listener produces a refusal at connect time instead. A reset during an established session therefore points at the far process, a middlebox, or a crash mid-request.

## The read side

Reads report the reset with a return of -1 and errno set to ECONNRESET. Data the peer sent before the reset may already be gone, since the stack can discard buffered input on reset. A clean end-of-file is different: recv returning zero bytes means the peer closed in an orderly way. Code that treats zero bytes and a reset the same way will hide real failures.

## Python handling

The helper below keeps the two cases apart.

```python
import socket

def recv_chunk(sock: socket.socket, size: int = 65536):
    """Return bytes, b"" for a clean close, or None if the peer reset us."""
    try:
        return sock.recv(size)
    except ConnectionResetError:
        return None
```

The caller that receives None must assume the last request may have been lost after the server started working on it.

## Retries and idempotence

A reset does not tell you whether the server ran the request. For reads, and for writes that carry an idempotency key, reconnecting and retrying is reasonable. For a payment or a row insert with no key, record the uncertainty and query the server state before repeating anything. Enable TCP keepalive if you need to notice a dead peer before you write into it. Without it, the first sign of a dead peer is often a reset on the next send.

## Reading the reset in a capture

A packet capture settles where the reset came from. A reset whose source address matches the server means the server's stack or its process sent it, so the server's logs are the next stop. A reset that arrives from an address in the middle of the path, or whose TTL and sequence numbers do not fit the server's recent traffic, points at a device on the route. Treat the second case as a network investigation rather than an application bug.


Two patterns cause most misdiagnosed resets. The first is a client that writes a request, half-closes its write side, and then reads, while the server closes before it has drained everything the client sent. The server's close with unread input triggers the reset that the client sees mid-read. The second is a retry that resends a request body the server already consumed, which produces a reset on the second connection and makes the first request look as though it failed. The first is fixed by draining input before the server closes. The second is fixed by keeping request bodies replayable only when the protocol says the operation is safe to repeat.
 Log the byte count of the last successful read or write as well, since it shows how far the exchange got before the reset arrived.
