# ECONNABORTED: software caused connection abort (errno 53)

ECONNABORTED reports that the local side of the stack tore a connection down, which is different from a peer reset, so the other end did not necessarily do anything wrong.

## How it differs from a reset

ECONNRESET arrives because the peer sent a reset segment. ECONNABORTED comes from the local side: the kernel or a local component abandoned the connection, for example because a firewall or security product killed the flow, or because the connection was torn down while it still sat in the listen queue. Under BSD-family numbering the value is 53, and the message reads "Software caused connection abort". Linux uses 103 for the same symbolic name.

## Where you meet it

Most programs see it from accept(). The POSIX description of accept lists it for a connection that was aborted after the handshake but before the application accepted it. The other place is a read or write on an established socket whose flow was dropped locally. Many runtimes hide the first case. The Go net package, for example, already retries accept internally when it sees this error, so a Go server rarely observes it there. You see it from writes and reads instead.

## Typical causes

A local packet filter or endpoint-security agent removed a flow it judged hostile or stale. A client gave up on a half-open connection while it waited in the accept backlog, so the server accepted a socket that was already dead. A host under memory pressure tore down sockets to recover resources. None of these say that the remote host failed, so a bug report should not blame the peer by default.

## Handling it in Go

When a write fails, check for this specific error with errors.Is, since the net package wraps the syscall value.

```go
package wire

import (
	"errors"
	"net"
	"syscall"
)

// Send writes msg and reports whether the caller should dial a new connection.
func Send(conn net.Conn, msg []byte) (reconnect bool, err error) {
	if _, err = conn.Write(msg); err == nil {
		return false, nil
	}
	if errors.Is(err, syscall.ECONNABORTED) {
		return true, nil
	}
	return false, err
}
```

## What to log

Record the local address, the remote address, and the byte count written before the error. Those three values separate a local policy action from a real network fault. If the same peer produces the error repeatedly while others succeed, look at the local filter first, since a rule that matches one destination is the usual cause.

## Telling it apart in traces

Look at what the socket did just before the error. If the last successful operation was an accept that completed normally and the next read fails at once, the local side dropped the flow shortly after the handshake. If the connection sat idle for a long time first, a local idle timeout or a stateful filter is the likelier cause. A packet capture separates the two cases cleanly. A peer reset always appears on the wire as a reset segment, while a local abort does not have to produce one, so a capture on the outbound interface that shows no RST is evidence that the local stack made the decision.


Servers under heavy connect traffic see this error most when clients open a connection and close it before the server gets to it. Each of those flows occupies a slot in the accept queue until the server calls accept, and if the client has already gone, the kernel discards the entry. Raising the backlog only helps when the accept loop is genuinely slow. When the loop is fast and the errors continue, the clients are opening connections they never use, and the fix belongs in the client's connection pool.
