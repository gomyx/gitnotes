# ENETRESET: network dropped connection on reset (errno 52)

ENETRESET is a socket error meaning the stack abandoned a connection because the network path under it was reset, so the session state is lost even though the application never asked to close it.

## The number depends on the system

The BSD-family numbering gives ENETRESET the value 52, with the message "Network dropped connection on reset". The Linux kernel uses 102 for the same symbolic name, so any log that records raw numbers will disagree between hosts. Compare against the symbolic name in the errno header and keep the number out of your decision logic.

## Which calls report it

It shows up on connected stream sockets, and the calls that surface it are the ones that move data on them, mainly recv and send. When the stack raises it depends on the implementation and on whether keepalive is enabled, so do not write code that assumes one specific trigger. Read the man page for the exact call on your target before relying on a particular path.

## Typical causes

Three situations account for most reports. A network interface went down or changed address while a TCP session was open, and the stack gave up on the old route. A laptop or handset switched between Wi-Fi and cellular, which changes the source address out from under the connection. A NAT or firewall dropped its state for the flow, and the stack reports the loss once traffic resumes. In each case the remote process may be perfectly healthy, which is why reconnecting is usually the right response.

## Handling it in C

The helper below treats ENETRESET the way a caller treats ECONNRESET: the connection is dead, so the caller should open a new one.

```c
#include <errno.h>
#include <sys/socket.h>
#include <sys/types.h>

/* Returns bytes sent (>= 0), -2 when the caller must reconnect, -1 for other errors. */
int send_or_reconnect(int fd, const void *buf, size_t len)
{
    ssize_t n = send(fd, buf, len, 0);
    if (n >= 0)
        return (int)n;
    if (errno == ENETRESET)
        return -2;
    return -1;
}
```

The caller should close the old descriptor and build a fresh socket rather than retry on the same one, because a reset socket does not come back on its own.

## Retry policy

Reconnecting with exponential backoff is safe for the transport. Replaying the request is a different question. The peer may have processed the bytes before the reset, so resend only operations that are idempotent, or include a request ID that the server can deduplicate. In Python, the same check is written as `exc.errno == errno.ENETRESET` on a plain OSError, because the standard library does not give ENETRESET its own exception subclass. Log the peer address and the attempt count, and cap retries so a flapping link does not spin forever.

## Tracing it on a live system

On Linux, strace shows the exact call that returned the error. Attach to the running process with `strace -f -e trace=network -p PID` and look for a line where the return value is -1 and the trailing comment names ENETRESET. That tells you whether the failure came from a send, a recv, or a socket option, which narrows the search faster than reading the application log. On the BSD side, use that system's own tracer, since the output format and the available filters differ.

Look at the gap between the last successful write and the error. A pause of several seconds usually means the path went away silently. An error right after a route or address change points at the interface. Count the errors per peer as well: one peer producing them over and over suggests that peer's path or NAT, while a spread across every peer suggests a local change such as an interface flap or a sleep and wake cycle.
