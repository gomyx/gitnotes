# EINPROGRESS (Operation now in progress, errno 36)

EINPROGRESS is the answer a nonblocking connect() gives when the handshake has started but cannot finish yet.

## Values

macOS uses 36 for EINPROGRESS, and Linux uses 115. The symbolic name is what matters. A connect() on a nonblocking socket returns -1 with this errno, and the connection continues in the kernel while the program does other work.

## Starting a nonblocking connect

Create the socket, switch it to nonblocking mode, and call connect(). On Linux the SOCK_NONBLOCK flag can be passed directly to socket(). macOS does not offer that flag, so set O_NONBLOCK with fcntl after creation. Either way, a return of -1 with EINPROGRESS is the expected outcome for a remote address, while a return of 0 means the connection completed at once, which happens for loopback and some local addresses.

## Completing the connection

The socket becomes writable when the handshake finishes, successfully or not. Wait for writability with poll, select, epoll, or kqueue, then ask the kernel what happened with getsockopt at level SOL_SOCKET and option SO_ERROR. A zero value means success. A nonzero value is the errno of the failed attempt, such as ECONNREFUSED or ETIMEDOUT, and it is the value to report, because the connect call itself has already returned.

Do not call connect again to check the result. A second call on the same socket returns EALREADY while the first attempt is pending, or EISCONN once it has succeeded, and neither answer says whether the peer accepted the connection.

## C example

The fragment below starts a connection, then reads SO_ERROR after the socket reports writability. It omits the wait itself, which belongs in the caller's event loop.

```c
int fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, 0);
if (connect(fd, (struct sockaddr *)&sa, sizeof sa) < 0 &&
    errno != EINPROGRESS) {
    /* failed immediately: report errno and close fd */
}

/* after POLLOUT fires */
int err = 0;
socklen_t len = sizeof err;
getsockopt(fd, SOL_SOCKET, SO_ERROR, &err, &len);
```

## Python view

On a nonblocking socket, socket.connect raises BlockingIOError whose errno is EINPROGRESS. socket.connect_ex returns the numeric code instead of raising, which suits loops that poll many sockets. In both cases the connection is still being established, so the code should register interest in writability and wait rather than report a failure. Treat EINPROGRESS as a state, not as an error, and reserve the error path for the SO_ERROR value read afterward.

## Resolution happens first

connect() takes a socket address, not a host name. Any name lookup must finish before the call, so the wait for writability covers only the transport handshake. A program that interleaves resolution with its event loop should keep the two phases distinct in its state machine, and apply its own deadline to each. Otherwise a slow resolver can hide behind a connect timeout.

## Trying several addresses

A host name often resolves to several addresses. A common approach starts an attempt to the first address, then starts a second attempt to another address if the first has not become writable within a short head start. The first attempt to succeed wins, and the losers are closed. Each attempt is its own socket with its own EINPROGRESS state, which keeps the bookkeeping simple and avoids the EALREADY trap that a reused descriptor creates.

## Writable is not the same as working

A zero SO_ERROR shows that the TCP handshake completed. It does not show that the service on the other end is reading requests. Protocols that need proof of life should send a minimal request or wait for the server's greeting before counting the connection as usable. Without that step, a connection to a port held by the wrong program can look healthy.

## Cleaning up after a failure

When SO_ERROR reports a failure, close the descriptor and treat the attempt as finished. Do not feed the same descriptor back into the event loop for a second wait, since its state no longer describes a live connection. Record the errno together with the destination address so the failure is visible in the logs.
