# EPFNOSUPPORT (Protocol family not supported, errno 46)

EPFNOSUPPORT reports that the kernel does not provide the protocol family requested in socket().

## Values

The value is 46 on macOS and 96 on Linux. The name says "protocol family", which in the sense of this error means the first argument of socket(), the domain. It is the sibling of EAFNOSUPPORT, and the two describe overlapping situations. Some systems reserve the first for the family itself and the second for its use with a given protocol, while others return one or the other for the same missing support, so handling should cover both names.

## Where it is raised

socket() is the only everyday call that produces this error. The kernel looks up the requested domain among the families it has built or loaded. If the lookup fails, the call returns -1 with the error set. Typical targets are IPv6 on a kernel compiled without it, a Unix-domain family in a stripped-down environment, or a specialised family such as a packet socket used outside its supported context.

The failure is decided at run time by the kernel configuration, not by the program. A binary built with support for a family can still meet this error when it runs on a host that has no such family, which happens with minimal containers and embedded images.

## Probing with a Go helper

Go calls socket() through the syscall package, and the returned error is a syscall.Errno value that compares directly to the constants. The helper below asks for an IPv6 stream socket and falls back to IPv4 when the kernel refuses the family. It treats EAFNOSUPPORT the same way, since both names describe a missing family on some systems.

```go
fd, err := syscall.Socket(syscall.AF_INET6, syscall.SOCK_STREAM, 0)
if err == syscall.EPFNOSUPPORT || err == syscall.EAFNOSUPPORT {
	// IPv6 not built in or disabled: use IPv4 for this run
	fd, err = syscall.Socket(syscall.AF_INET, syscall.SOCK_STREAM, 0)
}
if err != nil {
	return -1, err
}
```

## Deciding on a fallback

A fallback is appropriate when the program can work with a smaller set of families. A server that listens on every interface may still function on IPv4 alone, so it should bind to the family it can get and log which one it chose. A tool whose whole purpose is IPv6 should fail loudly instead, because silently switching families would hide the problem from its operator.

The decision should be made once, at startup, and recorded. Repeating the probe on every connection is wasteful, and it can give different answers if the configuration changes mid-run.

## Relation to other errors

Distinguish this from errors that arise after the socket exists. A bind or connect that fails with EAFNOSUPPORT points to an address whose family does not match the socket, which is a bug in the code, not in the kernel. EPFNOSUPPORT appears only while the socket is being created, so a failure after that point should be investigated elsewhere.

Checking the kernel configuration is the fastest way to confirm a missing family on a Linux host, since the set of loaded modules and sysctls shows what the kernel accepts. The probe in code remains the authoritative test on each target.

## Checking the running kernel

On Linux, the set of available families is visible under /proc/net and in the kernel configuration that a distribution ships. Asking the kernel directly with a probe is still the authoritative test, because a configuration file can describe a build that is not the one running. A probe during startup takes one system call and records the outcome for the rest of the run.

## Logging the result once

When a family is missing, a single line at startup naming the family and the errno is more useful than repeated failures later. Operators can then see at a glance which transports are active. A service that silently runs with fewer transports than its configuration requests is harder to debug than one that says so.
