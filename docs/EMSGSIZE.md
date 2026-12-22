# EMSGSIZE (Message too long, errno 40)

EMSGSIZE rejects a message that is too large for the socket or the network path to carry as one unit.

## Values

The number is 40 on macOS and 90 on Linux. The meaning is the same on both systems. The error is about a single send operation, not about the total amount of data a connection can carry, and it is most often met with datagram protocols because those preserve message boundaries.

## Where the limit comes from

Several limits can apply, and they are checked at different points. The socket layer refuses a datagram larger than its configured maximum, which can depend on the protocol and on the send buffer size. The IP layer refuses a packet larger than the path MTU when fragmentation is forbidden. On Linux, setting IP_MTU_DISCOVER to IP_PMTUDISC_DO asks the stack to set the don't-fragment bit, so an oversized UDP send fails with EMSGSIZE instead of being split. Raw sockets pass the full packet through, so the caller bears the whole burden of fitting it.

Stream sockets rarely return this error. TCP segments data itself, so a large write is accepted and sent in pieces. An application that sees EMSGSIZE from TCP is almost certainly using a datagram-style path or a custom framing layer.

## Choosing a safe size

For UDP over IPv4 on a standard 1500-byte Ethernet path, the payload that fits without fragmentation is 1472 bytes: 1500 minus the 20-byte IPv4 header and the 8-byte UDP header. Other links have smaller MTUs, and tunnels such as VPNs take more of the budget, so a fixed size is a guess. A common practice is to stay well below the estimate and to use path MTU discovery where it is available.

Splitting a message is the application's decision, because the receiver must reassemble it and must tolerate loss of any piece. Splitting changes the protocol, so it belongs in the design rather than in a retry loop.

## C example

The loop below sends a buffer in 1472-byte chunks after the first send reports the size error. It is a fallback sketch: a real protocol would add sequence numbers so the receiver can detect a missing chunk.

```c
ssize_t n = sendto(fd, buf, len, 0, (struct sockaddr *)&dst, dstlen);
if (n < 0 && errno == EMSGSIZE) {
    size_t chunk = 1472;   /* 1500 - 20 IPv4 - 8 UDP */
    for (size_t off = 0; off < len; off += chunk) {
        size_t m = len - off < chunk ? len - off : chunk;
        if (sendto(fd, buf + off, m, 0, (struct sockaddr *)&dst, dstlen) < 0)
            break;
    }
}
```

## Python notes

socket.sendto on a UDP socket raises OSError with errno EMSGSIZE when the datagram cannot be sent whole. Python does not split the data for you, so the caller must do it. Keeping a constant such as MAX_PAYLOAD near the protocol definition makes the limit visible and testable. Unit tests should exercise a payload one byte above the limit, since that is the boundary where the error first appears.

## Receive side behaviour

The receiving end does not report EMSGSIZE. A datagram larger than the buffer passed to recv is truncated, and the excess bytes are discarded. On Linux, recvmsg sets MSG_TRUNC in the message flags when that happens, and passing MSG_TRUNC to recv reports the full length of the datagram without copying it. Receivers should check that flag or compare the returned length with the buffer size, since silent truncation looks like corrupted data further up the stack.

## Sizing buffers consistently

Sender and receiver should share one definition of the maximum datagram size. When the two sides are built from different sources, one may assume a larger limit than the other, and the failure then appears only for large messages, which makes it look intermittent. A constant in a shared header, with a comment giving the arithmetic, prevents the mismatch.

## Interaction with send buffers

The send buffer size limits how much unsent data a socket can hold, and on some systems a datagram larger than that buffer is refused outright. Raising the buffer with SO_SNDBUF is a legitimate fix when the limit is the constraint, but the value the kernel reports back can differ from the one requested. Read it again with getsockopt after setting it.
