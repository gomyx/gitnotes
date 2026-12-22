# EOPNOTSUPP: Operation not supported on socket

EOPNOTSUPP is returned when a socket call asks for something the socket's type or protocol cannot do, such as an out-of-band send on a socket that has no such channel.

The value is 102 on macOS, where the strerror text is "Operation not supported on socket". On Linux the value is 95, and Linux uses the same number for ENOTSUP, so a Linux program may see the two names interchangeably. macOS keeps them distinct: ENOTSUP is 45 and is the general "not supported" code.

## Calls that return it

The usual sources are `recv` and `send` with flags, `setsockopt` with an option the protocol does not implement, and `listen` or `accept` on a socket type that cannot accept connections. A datagram socket asked to listen, or a stream socket asked to send with MSG_OOB on a protocol without that feature, are typical examples.

The error is about the combination of socket and request. The same call on a different socket type can succeed, so the first step is to print the socket's type and protocol at the point of failure.

## Why the names overlap on Linux

Linux defines EOPNOTSUPP and ENOTSUP as the same value, and some library code checks for ENOTSUP only. A check for one name therefore catches the other on Linux, but not on macOS. Code that is meant to run on both should test for both names, with the macOS value kept separate from the Linux one.

This is a frequent source of bugs in ported code. A fallback written against a Linux system may never trigger on macOS, because the value reported there is the other name.

## Checking an option before relying on it

Many socket options exist only for some protocols, so the most useful defensive step is to try the option, read the error, and fall back. The example below sets a socket buffer size and treats EOPNOTSUPP as "keep the default".

```c
#include <errno.h>
#include <sys/socket.h>

int set_recv_buffer(int sock, int bytes) {
    if (setsockopt(sock, SOL_SOCKET, SO_RCVBUF, &bytes, sizeof bytes) == 0)
        return 0;
    if (errno == EOPNOTSUPP || errno == ENOTSUP)
        return 1;  /* option not implemented here: keep the system default */
    return -1;
}
```

Testing both names inside one condition is harmless on Linux and necessary on macOS, where the two values differ.

## Handling it in a program

Decide early which features the program needs and check them at startup, not in the middle of a request. A server that depends on out-of-band data can refuse to start on a protocol that lacks it, while a client may fall back to a plain send with a framing field.

Report the socket type in the error message. "Operation not supported" alone does not say which of several calls failed, and the type usually explains it.

## Mistakes to avoid

Treating EOPNOTSUPP as a network fault wastes time. Calling the same operation again on the same socket does not help, because the socket will keep refusing it. The third mistake is checking only ENOTSUP, which misses the macOS value of EOPNOTSUPP entirely.

## Protocol families and option tables

Whether an option is supported depends on the protocol family as well as the socket type. The same level and option number can be valid for an internet socket and refused for a local socket, so a table of required options should record the family with each entry. Keep the table next to the code that uses it, and update it when the program adds a new address family.

## Testing the fallback

A fallback path that is never exercised tends to rot. Run the program once against a socket type that is known to refuse the option, and confirm that the program still starts and logs the fallback. This check is cheap, and it catches the case where a fallback was written for one platform's error name and silently stops working on the other.
