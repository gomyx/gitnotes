# ENOTCONN: socket is not connected (errno 57)

ENOTCONN is raised when a socket operation needs a connected peer and the socket has none, which usually points at a missed step in the setup sequence rather than a network fault.

## Values

BSD-family systems give 57, with the message "Socket is not connected". Linux uses 107 under the same symbolic name. Python raises a plain OSError with errno set, because the standard library has no dedicated subclass for this value, so match on the errno attribute.

## Calls that return it

send, recv, and getpeername can all report ENOTCONN. Calling send on a stream socket before connect has finished is the classic trigger. getpeername is a useful probe, since it fails on any socket that has no peer, and it tells you whether a connection still exists before you write anything into it. Some stacks also report the error on a socket after the peer has gone away, so treat it as a dead connection there rather than as a bug in your ordering.

## Causes in practice

The most common case is a program that creates a socket, sets options, and sends before the connect call has returned. A non-blocking connect that is still in progress behaves the same way until the socket becomes writable. Code that caches a socket across a reconnect is the second common source, because the cached descriptor may still refer to the old, now-closed connection while the new one is being set up on a different descriptor.

## Python guard

The guard below turns the error into a clear message at the point where the mistake happened.

```python
import errno
import socket

def send_all(sock: socket.socket, data: bytes) -> None:
    try:
        sock.getpeername()
    except OSError as exc:
        if exc.errno == errno.ENOTCONN:
            raise RuntimeError("send before connect completed") from exc
        raise
    sock.sendall(data)
```

## Fixing the order

The guard above is a diagnostic. The real fix is to call connect, wait for it to complete, and only then send. With a non-blocking socket, wait for writability with select or the selectors module, then read SO_ERROR before using the socket. If SO_ERROR is nonzero, the connect failed, and the number it carries is the real cause. Logging that number is far more useful than logging ENOTCONN, which only tells you the socket was not ready.


Write one test that sends on an unconnected socket and asserts the errno on the raised exception. Write a second test that sends after the peer has closed its end and checks that the caller handles the failure as a dead connection. Those two tests keep the behavior stable, so a refactor that reorders the setup steps fails loudly instead of shipping a race.


The state of a TCP socket is visible while the process runs. On Linux, `ss -tnp` lists each connection with its state: ESTAB for a working session, or SYN-SENT for one still waiting on the handshake. A socket that never leaves SYN-SENT points at the connect step, while a socket that reached ESTAB and then reports this error on send points at a peer that has since gone away. Checking the state before blaming the code narrows the search quickly, because the two cases need different fixes.

## Reconnect with a new socket

Do not reuse a descriptor after a failed connection or after the peer has dropped it. On some systems a socket that has been shut down or has lost its peer keeps reporting this error on every later call, so a reconnect that reuses the same descriptor fails forever. Creating a new socket for each attempt costs little and removes the whole class of stale-state bugs. Close the old descriptor first so that a long-running process does not slowly leak them.
