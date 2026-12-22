# EPROGMISMATCH: the program exists but not at the version you asked for

EPROGMISMATCH is the errno value for an RPC reply that reports the requested program is registered on the server, but not under the version number the client sent.

## Numbers by platform

macOS defines the value as 75 with the text "Program version wrong". On x86-64 Linux the number 75 is EOVERFLOW, which is a serious mix-up for anyone who copies a raw number between systems. The symbol EPROGMISMATCH is absent from glibc, so a Linux build never sees it by name. Refer to it only through a guard.

## How the reply carries the answer

A version mismatch is not a bare failure. The server's reply includes the lowest and the highest program version it supports. The client library passes that information up in the call's status, and errno is set to this value. A caller that ignores the bounds can only report the failure, while a caller that reads them can pick a version the server accepts.

## Common sources

- Mixing protocol generations, for example a client that speaks one version of a file protocol against a server that has retired it.
- A server pinned to an old release that has not added the newer version.
- A client library that defaults to a version the server was never configured to offer.

The fix is usually a configuration change: choose a mount option, a protocol version, or a server upgrade that both sides share.

## Negotiating in C

The loop below tries the newest version first and steps down through the range. It stops on any error that is not this one, which keeps genuine network faults from being mistaken for a version problem:

```c
#include <errno.h>
#include <stdio.h>

int negotiate(int newest, int oldest, int (*try_version)(int)) {
    for (int v = newest; v >= oldest; v--) {
        if (try_version(v) == 0)
            return v;
#ifdef EPROGMISMATCH
        if (errno != EPROGMISMATCH) {
            perror("negotiate");
            return -1;
        }
#else
        return -1;
#endif
    }
    fprintf(stderr, "no mutually supported version\n");
    return -1;
}
```

## Python handling

Compare exc.errno with getattr(errno, "EPROGMISMATCH", None). Because the value is absent on some platforms, a None result must mean "not this error", so write the comparison so that None never matches an integer. When the rejection repeats across all versions, stop and surface the failure rather than cycling indefinitely.

## Why it matters for logs

Record both the version you asked for and the range the server reported. Those two numbers explain the failure in a single line, and they are what a server administrator needs to decide whether to upgrade the server or lower the client's request.

## Version ranges seen in practice

Each program number carries its own set of versions, and the client and server negotiate only within the overlap. The NFS program has historically offered versions 2, 3, and 4, and the mount program has offered versions 1 through 3. A client that hard-codes a single version outside the server's overlap receives this error, while a client that starts at the highest version it knows and steps down finds the common one. Remember that a range reported by the server describes what it accepts for that program, not what the network path supports, so a firewall cannot produce this reply.

## Caching a negotiated version

Negotiation costs a round trip, and the result rarely changes for a given server. Cache the version that succeeded, keyed by host and program number, and invalidate the entry when a later call fails with this error. Keeping the cache in memory for the life of a process is usually enough, since a server upgrade is an event a long-running client will see as a fresh mismatch.
