# EPROTONOSUPPORT (Protocol not supported, errno 43)

EPROTONOSUPPORT says the kernel has no implementation for the protocol number passed to socket().

## Values

The number is 43 on macOS and 93 on Linux. It is raised by socket creation and by nothing else in common use. The name refers to the protocol argument, the third parameter of socket(), not to the socket type or address family, which are checked separately.

## Causes

The usual cause is a protocol number that does not belong with the chosen family and type. Asking for IPPROTO_UDP together with SOCK_STREAM is a mismatch, because UDP is a datagram protocol. The kernel searches its table for a stream implementation of UDP, finds none, and returns this error.

A kernel that lacks the module for a protocol gives the same answer. SCTP on Linux is the familiar case: when the SCTP module is not loaded, a socket requesting IPPROTO_SCTP fails with EPROTONOSUPPORT even though the code is correct. Minimal container images and embedded kernels sometimes omit protocols in this way, so a program that works on a developer laptop can fail in deployment.

## Protocol zero

Passing 0 as the protocol asks the kernel to choose the default for the given family and type. For AF_INET with SOCK_STREAM that default is TCP, and for SOCK_DGRAM it is UDP. Most code should pass zero unless it needs a specific non-default protocol. Naming the protocol explicitly is useful for documentation, but it is also where a wrong number can creep in unnoticed.

## Python example

In Python, the error arrives as an OSError from socket.socket. A fallback to protocol zero is safe only when the caller does not depend on the specific protocol, so the code should say so. The sketch below retries once with the default when the requested protocol is refused, and re-raises for anything else.

```python
import errno
import socket

def open_stream(protocol: int = 0) -> socket.socket:
    try:
        return socket.socket(socket.AF_INET, socket.SOCK_STREAM, protocol)
    except OSError as exc:
        if exc.errno == errno.EPROTONOSUPPORT and protocol != 0:
            return socket.socket(socket.AF_INET, socket.SOCK_STREAM, 0)
        raise
```

## Checking support before use

Where a deployment depends on an optional protocol, probe for it during startup and record the result. A single attempt at socket creation is cheap and gives a definitive answer on that machine. Reporting the errno alongside the protocol name in the startup log lets an operator fix the module load without reading source code.

## Protocol numbers from the system

Protocol numbers are defined in netinet/in.h, with names such as IPPROTO_TCP, IPPROTO_UDP, and IPPROTO_SCTP. The system also keeps a table of named protocols that programs can query. In Python, socket.getprotobyname resolves a name such as tcp to its number, which avoids hardcoding values that differ between platforms. A program that accepts a protocol name from configuration should resolve it through that function and report an unknown name before attempting socket creation.

## Modules and build options

On Linux, several protocols are optional kernel modules. SCTP is the best known example, and its absence produces this error even when the protocol number is correct. Checking whether the module is loaded, and loading it where the deployment allows, fixes the problem. Where the module cannot be added, the program should fall back to a protocol it can use, or stop with a message that names the missing component.

Kernels built without a feature also omit its protocol, so a minimal image may lack protocols that a full distribution provides. Testing on the same image that will run in production catches this before deployment.

## Raw sockets

Raw sockets require elevated privilege, and a denial there produces a permission error rather than this one. Mixing up the two can send an investigation in the wrong direction, so when a raw socket fails, check the privilege error first and the protocol support second.
