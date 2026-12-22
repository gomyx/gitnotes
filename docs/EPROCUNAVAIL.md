# EPROCUNAVAIL: the program has no procedure with that number

EPROCUNAVAIL is the errno value an RPC server returns when a request names a procedure number that is not implemented for the program and version being called.

## The number on each platform

macOS defines this value as 76 with the description "Bad procedure for program". Linux assigns number 76 to ENOTUNIQ on x86-64, a name meaning a name is not unique on the network, and glibc provides no EPROCUNAVAIL. Use the Go or C guard shown below rather than depending on the number, because the same integer means different things on each system.

## Where it comes from

The RPC server examines the procedure number in the call header. If that number is outside the table the service registered, the server sends a reply with a procedure-unavailable status, and the client library reports it through this errno. Several cases produce the same reply, so the value alone does not say which one applies.

## Typical causes

- The client was built from a newer protocol definition that adds procedures the server lacks.
- The call uses the wrong procedure number from an earlier or later version of the same program.
- A third-party implementation does not implement every optional procedure and rejects the rest.

Because the failure is tied to a single procedure, other calls to the same server can succeed. That pattern is a strong hint that the protocol version is right and only one procedure is missing.

## A Go helper

Go exposes raw errno values through the syscall package. Comparing with errors.Is works across wrapped errors, and the platform check prevents a Linux process from mistaking another errno for this one:

```go
package rpcerr

import (
	"errors"
	"runtime"
	"syscall"
)

// IsProcUnavailable reports whether err carries EPROCUNAVAIL on darwin.
func IsProcUnavailable(err error) bool {
	if runtime.GOOS != "darwin" {
		return false
	}
	return errors.Is(err, syscall.Errno(76))
}
```

## Handling it in C and Python

In C, guard the symbol with #ifdef EPROCUNAVAIL and compare errno after a failed call. In Python, use getattr on the errno module and compare against the errno attribute of the OSError you catch. In both languages, the sensible response is to disable the single optional feature and continue, not to retry, since a missing procedure does not appear on a second attempt.

## Reporting

Include the program number, the version, and the procedure number in the error message. Those three values let a maintainer compare the client against the server's published interface without guessing which call failed.

## Procedure zero

By convention, procedure number 0 in every ONC RPC program is a null procedure that takes no arguments and returns no data. Clients use it as a liveness probe, and a server is expected to answer it for every version it registers. A program-version pair that answers the null call but rejects a later procedure is a strong sign of an implementation that only covers part of the protocol. Probing procedure 0 first lets a client tell a missing service apart from a missing procedure before it sends real arguments.

## Feature detection pattern

A common way to avoid this error is to probe for an optional procedure once, at connection time, and record the answer. The program then chooses either the richer call or the baseline call for the rest of the session. This keeps the hot path free of failed calls and makes the capability visible in a debug log, which is far more useful to a maintainer than a stream of individual rejections.
