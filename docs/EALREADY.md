# EALREADY (Operation already in progress, errno 37)

EALREADY means the socket already has a connection attempt underway, so starting another one is pointless and the kernel refuses.

## Values and names

The number is 37 on macOS and 114 on Linux. It is the sibling of EINPROGRESS: the first call said "started", and this one says "still going". Programs that retry connections in a loop are the usual source, because they assume each attempt begins from a clean state when the kernel still holds the previous one.

## When it happens

A nonblocking connect() on a socket whose earlier connect() has not finished returns EALREADY. The kernel is still negotiating the handshake for the original address, and a second request does not change that. The same condition appears with TCP Fast Open and with some other kernel-managed operations that accept a nonblocking start, but ordinary stream sockets are where most reports come from.

A timeout is the typical trigger. A client waits a fixed interval, decides the attempt has failed, and calls connect again on the same descriptor. Because the original SYN may still be retransmitting, the second call gets EALREADY and the client loops without making progress.

## Correct recovery

Stop reusing the descriptor. When the wait expires, close the socket, create a new one, and start the connection from scratch. This is portable, because POSIX leaves the state of a socket after a failed connect unspecified. Track each attempt by its socket, not by an address, so the loop never revisits an old descriptor.

Give the attempt a deadline that the event loop enforces. Sleeping for a fixed period and checking afterward wastes time on successful connections and still races the kernel on slow ones.

## Python sketch

connect_ex returns the code rather than raising, which makes it easy to separate the outcomes. Zero or EISCONN means the connection is up. EINPROGRESS and EALREADY mean wait, which is why the helper below returns False for both and leaves the decision to the caller.

```python
import errno
import socket

def start_connect(sock: socket.socket, addr) -> bool:
    code = sock.connect_ex(addr)
    if code in (0, errno.EISCONN):
        return True
    if code in (errno.EINPROGRESS, errno.EALREADY):
        return False          # keep waiting for writability
    raise OSError(code, errno.errorcode.get(code, "unknown"))
```

## Platform notes

The two systems use different numbers, but both expose the names through the errno module and the C headers, so portable code never needs the numeric values. CPython maps EALREADY to BlockingIOError when a connect raises, the same class it uses for EINPROGRESS. Handling both in one except clause is correct, but the handler must not treat either one as a failed connection.

## Kernel state after a failed attempt

Once a connection attempt has failed, most systems leave the socket in a state where another connect call is not a reliable retry. The same descriptor may report stale errors, or it may refuse the new address entirely. Close it, create a new socket, and start over. The cost is one system call, which is negligible next to the connection timeout that caused the retry in the first place.

## Limiting simultaneous attempts

A client that retries aggressively can open many sockets to one destination while earlier attempts are still pending. Each socket holds a local port and kernel memory until it resolves. Capping the number of concurrent attempts per destination, and waiting for a slot before starting another, keeps the client from exhausting ports and keeps the remote server from seeing a burst of half-open connections.

## Testing the retry path

A test that forces a slow handshake exercises this code path. A listener with a full backlog, or a firewall rule that silently drops SYN packets, produces an attempt that stays pending long enough for the timeout to fire. Verifying that the retry creates a new socket, and that the old one is closed, catches a class of bug that stays invisible until production traffic reaches the same condition.
