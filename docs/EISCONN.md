# EISCONN: socket is already connected (errno 56)

EISCONN is the answer a socket gives when you ask it to connect, or to address a peer, while it is already attached to one, so the request is redundant rather than wrong in most programs.

## Value and wording

BSD-family systems report 56 with the message "Socket is already connected". Linux uses 106 under the same symbolic name. The error is about socket state, so it says nothing about whether the remote host is reachable.

## Calls that return it

connect() on a socket that has completed a connection returns EISCONN if you call it again. sendto() on a connected stream socket can return the error when you supply a destination address, because the socket already has one. Datagram sockets are where the second case is common in practice.

## How it happens in real code

The most frequent path is a retry after an interrupted connect. A signal can interrupt connect with EINTR, but the handshake keeps going in the kernel. A naive retry that calls connect again may then see EISCONN if the first attempt actually finished, or EALREADY while it is still in progress. Treating EISCONN as success avoids opening a second socket that would never be used.

## Checking before you trust it

Treating EISCONN as success is correct only if the socket is connected to the peer you wanted. Call getpeername() to confirm the address. A socket reused from a pool might still hold an old peer, and that would silently send your data somewhere else. The helper below wraps the check so the caller does not repeat it.

```c
#include <errno.h>
#include <sys/socket.h>

/* Connect fd to addr. Returns 0 on success, -1 on error with errno set. */
int connect_to(int fd, const struct sockaddr *addr, socklen_t addrlen)
{
    if (connect(fd, addr, addrlen) == 0)
        return 0;
    if (errno == EISCONN)
        return 0; /* caller must confirm the peer with getpeername() */
    return -1;
}
```

## Pool and reuse

Connection pools are the place where this bites hardest. A pooled socket returned to the caller in a connected state should never be passed to connect again, so the pool should expose a send path and keep connect calls out of it. If a bug lands you in this branch, the peer you think you reached is probably not the one you are talking to, and that deserves a log line of its own.


In strace or a similar tracer, a connect that returns EISCONN usually follows an earlier connect on the same descriptor that returned EINPROGRESS or was interrupted by a signal. That pairing shows the retry happened after the first attempt had already started, which is the case the helper above is built for. If you see EISCONN with no earlier connect in the trace, the socket came from somewhere else, and the first thing to inspect is the code that handed it over.

## Non-blocking sockets

With a non-blocking socket, the first connect returns EINPROGRESS. Wait for writability with poll or select, then read SO_ERROR with getsockopt. A zero SO_ERROR means the connection is up, and a later connect on the same socket returns EISCONN, which is the cue to move on rather than retry. A nonzero SO_ERROR is the real failure and the number to log, not EISCONN.


When the helper returns success on EISCONN, log that the connect was already complete and record the descriptor number. A single log line per occurrence makes it easy to tell a harmless retry from a socket that was handed over in a connected state by mistake, which is the case that needs a fix.
