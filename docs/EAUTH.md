# EAUTH: credentials were rejected by the authentication step

EAUTH is the errno value meaning an authentication check failed, so the request was refused because the supplied credentials did not verify.

## Numbers across systems

macOS defines EAUTH as 80, with the description "Authentication error". On x86-64 Linux the number 80 is ELIBBAD, which signals a damaged shared library, and no EAUTH symbol exists in glibc. A Go program that wants to recognise this error must therefore check the operating system before it compares values, since the same integer means something unrelated on Linux.

## Where it comes from

On macOS the value reaches a caller through tools that talk to network services with their own authentication, most notably the mount and NFS helpers, and through the RPC layer that carries those credentials. The kernel does not hand out EAUTH for an ordinary file open. Expect it when a remote service refuses the identity presented to it, and check the credential flavour the tool actually sent.

## What usually goes wrong

- The user or host name in the request does not exist on the server, or maps to a different identity there.
- The server requires a stronger credential type than the client offered, which is a neighbouring case covered by the need-authenticator error.
- A stored ticket or password has expired, and the tool did not refresh it before the attempt.
- Clock skew between machines causes a time-sensitive credential to be rejected.

## Go: guarding the platform-specific value

The helper below returns true only on macOS and only for the matching value. It avoids the Linux collision entirely:

```go
package authcheck

import (
	"errors"
	"runtime"
	"syscall"
)

// IsAuthRejected reports whether err is EAUTH on darwin.
func IsAuthRejected(err error) bool {
	if runtime.GOOS != "darwin" {
		return false
	}
	return errors.Is(err, syscall.Errno(80))
}
```

## Handling it in C and Python

In C, test the symbol with #ifdef EAUTH before comparing errno, and print the identity that was sent so the failure can be traced. In Python, use getattr(errno, "EAUTH", None) and compare the errno attribute of the caught OSError against it. Do not retry automatically with the same credentials; a rejection is not transient, and repeated failures can lock an account on some servers.

## Next steps for an operator

Confirm which identity the request used, then check that the account exists and has access on the server. If the credential is a time-limited token, refresh it and make sure both hosts share an accurate clock. Only after those checks should the request be attempted again.

## Keeping credentials out of logs

An authentication failure tempts a developer to print the whole request, but the request carries the identity and sometimes a token or a password hash. Log the account name and the service, and mask anything that looks like a secret before writing it. A log that contains a working token turns one failure into a security incident, so review what the error handler prints as carefully as the success path.

## Retry and lockout behaviour

Some servers count failed authentication attempts and lock an account after a threshold, so a loop that retries quickly can turn a single wrong password into a lockout for a real user. A tool that must report this error should stop after one attempt, surface the failure, and leave the decision to the operator. When a retry is justified, such as after a token refresh, make the refreshed credential the only change between attempts so the cause of any further failure stays clear.
