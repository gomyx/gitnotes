# EAFNOSUPPORT (Address family not supported by protocol, errno 47)

EAFNOSUPPORT means an address family is not usable with the socket or protocol it was paired with.

## Values

The value is 47 on macOS and 97 on Linux. The full message reads "Address family not supported by protocol family", which captures the central idea: the address family named in an address or in socket() is not one that the chosen protocol accepts. The error comes from more than one place, so the context of the failing call matters more than the errno by itself.

## Two places it appears

In socket(), the error means the kernel does not offer the requested address family at all. A host with IPv6 disabled at boot is a common case on Linux, where socket(AF_INET6, ...) fails with this errno. The program is correct, and the remedy is a configuration change or a fallback to IPv4.

In bind(), connect(), or sendto(), the error means the address's family does not match the socket's family. An IPv6 sockaddr handed to a socket created as AF_INET is the typical mistake. This one is a bug in the calling code. The socket was created correctly, and the address was built or selected incorrectly, often because a name resolver returned an IPv6 result that the code then used with an IPv4 socket.

## Matching families in Python

Python's socket.getaddrinfo returns each candidate with its family already set. The safe pattern is to create the socket from the family of the address being used, not from a fixed constant. The loop below does that, closes each failed socket, and reports the last error if none succeeds.

```python
import socket

def connect_any(host: str, port: int) -> socket.socket:
    last = None
    for family, socktype, proto, _, addr in socket.getaddrinfo(
            host, port, type=socket.SOCK_STREAM):
        s = socket.socket(family, socktype, proto)
        try:
            s.connect(addr)
            return s
        except OSError as exc:
            s.close()
            last = exc
    raise last if last else OSError("no addresses resolved")
```

The standard library's socket.create_connection already implements this pattern, so application code rarely needs its own copy. Writing it out is useful mainly when the connection logic needs custom timeouts or logging.

## Hosts without IPv6

Environments that disable IPv6 still resolve AAAA records in some configurations, which produces addresses that cannot be used. Clients that try IPv6 first then wait for the failure pay a delay on every connection. Ordering addresses so that the family the host supports comes first, or trying both families concurrently with a short head start, avoids that wait.

## Checking in C

In C, compare the sa_family field of the address against the family the socket was created with before calling connect or bind. A mismatch caught in your own code gives a clearer message than the errno from the kernel.

## Address families that exist but are off

A family can be compiled into a kernel and still be disabled at boot. Options for turning off IPv6 are typically kernel command-line parameters or sysctl settings, and they change the behaviour of socket creation rather than of the address itself. A host in that state refuses AF_INET6 sockets with this errno, even for loopback, so a program that must run on such hosts should treat the family as optional.

## Address structures and their sizes

A sockaddr_in and a sockaddr_in6 differ in size, and the family field at the start of each identifies which one the kernel should read. Passing a structure whose family field disagrees with the socket is what produces the mismatch error. Zeroing the structure before filling it and setting the family last makes the intent clear, and it prevents a stale family value from an earlier use of the same buffer.

## Mapped addresses

Some dual-stack configurations accept IPv4 addresses on an IPv6 socket through address mapping. Whether mapping is enabled is set by a socket option and a system setting, and the defaults differ between platforms. A program that depends on mapping should set the option explicitly and test the result, instead of assuming each system behaves alike.
