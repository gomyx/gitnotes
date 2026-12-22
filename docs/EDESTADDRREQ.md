# EDESTADDRREQ (Destination address required, errno 39)

EDESTADDRREQ means a datagram send was attempted without naming a destination, either as a call argument or through a prior connect().

## Values

The number is 39 on macOS and 89 on Linux. Both systems use the same symbolic name, so comparisons should be written against the name. The error belongs to the group of socket errors that describe a mismatch between how a socket was set up and how it is being used, which is why it usually shows up in code that has been refactored between connected and unconnected styles.

## Unconnected datagram sockets

A UDP socket does not have a peer until one is specified. It can be used in two ways. One is to call connect(), which records a default destination in the kernel without sending any packet. After that, plain write and send calls go to the recorded address. The other is to supply the address on every call through sendto or sendmsg. If neither was done, the kernel has nowhere to send the data and returns EDESTADDRREQ.

The same rule applies to raw sockets and to other datagram protocols. Stream sockets never report this error, because their destination was fixed by the connection handshake before any data moved.

## Diagnosing the send path

Look for a send or write call on a socket that was created with SOCK_DGRAM and never passed through connect or sendto with an address. A helper that receives a file descriptor from another module is a common place where the setup is lost. The fastest test is to log the destination immediately before the call. If the log shows an empty or unset address, the socket is almost certainly unconnected.

A related confusion arises when a socket is connected and then used with sendto with a null address. Some systems treat that as a request for the default peer, while others report the error. Passing the address explicitly avoids the question.

## Go example

Go separates the two styles by type. A net.PacketConn from ListenPacket is unconnected, so each write names its destination. A net.UDPConn from DialUDP is connected, so Write works without an address. The sketch below uses the unconnected form.

```go
conn, err := net.ListenPacket("udp", ":0")
if err != nil {
	log.Fatal(err)
}
defer conn.Close()

if _, err := conn.WriteTo(msg, dst); err != nil {
	log.Printf("send to %v: %v", dst, err)
}
```

## Checking in C and Python

In C, the fix is to call sendto with the address or to call connect once when the peer is known. Checking errno against EDESTADDRREQ after a failed send identifies the case, but the reliable repair is in the setup code.

In Python, socket.sendto requires an address for a UDP socket that has not been connected. Calling socket.send on an unconnected socket raises OSError with the errno set to EDESTADDRREQ. Calling connect first and then using send is the simplest correction, and it also lets the kernel reject packets from other sources on that socket.

## Connected datagram sockets and errors

After connect(), a UDP socket filters incoming packets to the peer it names. A later receive can report an error that the peer's host produced, such as an ICMP port-unreachable message from a host with no listener. On Linux that surfaces as ECONNREFUSED on a later send or receive, which is a different errno from the one this note covers. Code that expects EDESTADDRREQ on a connected socket will never see it, because the destination is no longer missing.

## Mixing the two styles

A helper that sometimes connects and sometimes does not makes this error hard to predict. Choosing one style per socket, documented at creation, keeps the send path simple. Connected sockets suit a single peer that the program talks to repeatedly, such as a DNS client. Unconnected sockets suit a server that answers many clients from one port, since each reply names its recipient.

## Checking the address before send

A short guard that rejects an empty destination before the call turns the errno into an assertion with a useful message. The guard costs nothing and catches the case where a configuration field was never filled in, which is the usual source of a missing address at send time.
