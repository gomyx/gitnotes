# EPROTO: Protocol error

EPROTO means that the other side of a conversation broke the rules of the protocol in use, so the local call cannot complete in a meaningful way.

The value is 100 on macOS and 71 on Linux, and the strerror text is "Protocol error" on both. It is a general signal rather than a specific fault, and the useful information lives in the protocol that was running when it appeared.

## Where it comes from

POSIX associates the value with STREAMS, where a module may reject a message whose type or sequence violates the stream's rules. Outside STREAMS, the same meaning is used by libraries and drivers that implement their own framing or state machine. A peer that sends an unexpected message, a message out of order, or a field with an impossible value can cause the local side to return EPROTO.

Because the error is raised by the layer that detects the violation, the call that returns it may be far from the code that caused the problem. A bad packet from a remote host can surface as EPROTO on the next read, and a version mismatch can show up only after a handshake has completed.

## What to check

Start with the protocol version on both ends. Mismatched versions are the most frequent cause, because a newer peer may send an optional field that an older one treats as invalid. Next, look at the sequence of messages. Many protocols require an acknowledgment before the next request, and a client that sends early produces this error on a well-behaved server.

Capture the traffic if the failure can be reproduced. A short packet trace, or a log of the messages the program sent and received in order, usually shows the violation directly. Keep the capture limited to the failing connection, because the logs of a busy service can hide the one bad message.

## Handling it in Go

Go's `syscall` package exposes EPROTO on both systems. A client that talks a framed protocol can use `errors.Is` to separate a protocol violation from a plain transport failure, then close the connection and reset its state.

```go
package client

import (
	"errors"
	"net"
	"syscall"
)

// classify decides whether a failed exchange should reconnect or give up.
func classify(err error) string {
	var ne net.Error
	switch {
	case errors.Is(err, syscall.EPROTO):
		return "protocol violation: reset session"
	case errors.As(err, &ne) && ne.Timeout():
		return "timeout: retry later"
	default:
		return "other: report"
	}
}
```

Resetting the session is the safe response to a protocol violation, because the state on both sides is no longer trustworthy. Retrying on the same connection usually repeats the failure.

## Practical handling

Record the last few messages before the error along with the peer's version and any negotiated options. Treat repeated EPROTO from the same peer as a compatibility problem and surface it to an operator rather than hiding it behind a silent reconnect loop.

Do not change the protocol to avoid the error without understanding which side is wrong. Patching the client to accept an invalid message may hide a real defect in the server, and the defect will reappear in other clients.

## Mistakes to avoid

Assuming EPROTO is a local bug is common, and so is assuming it is always the remote side's fault. Both are possible. The other frequent error is retrying on the same socket or stream without resetting state, which keeps the violation in place and makes later failures harder to attribute.
