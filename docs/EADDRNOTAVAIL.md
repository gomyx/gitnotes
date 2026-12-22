# EADDRNOTAVAIL (Can't assign requested address, errno 49)

EADDRNOTAVAIL says the address a program asked for cannot be used right now, because no local interface carries it or no ephemeral port is free.

## Values

The value is 49 on macOS and 99 on Linux. The error text is "Can't assign requested address", which is a little misleading: the problem is often not that the address is unassignable but that the local side of the connection cannot be chosen at this moment. Two distinct situations share the errno, and they need different fixes.

## Address not on this host

bind() fails with this error when the requested local address is not configured on any interface. A program that hardcodes an address, reads it from a stale configuration file, or keeps an address after a DHCP lease changed will hit it. VPN clients that tear down their interface while a service is still bound to its address produce the same failure on the next start.

The repair is to bind to the wildcard address, which accepts traffic on every interface, or to read the current address at startup. Listing the configured addresses on the host confirms what is actually present. On Linux, the ip command shows them, and on macOS ifconfig does the same job.

## Ephemeral port exhaustion

connect() from a client chooses a local port automatically. When many outbound connections to the same destination are in flight, or when closed ones linger in TIME_WAIT, the pool of free ephemeral ports can run out, and the kernel reports EADDRNOTAVAIL. The pool is set by the system, and its size differs between Linux and macOS, so the exact limit is a fact to check on the target machine rather than assume.

Reducing the churn helps more than enlarging the pool. Reuse persistent connections, pool them in the client, and avoid opening a new socket per request. Holding a single connection per destination removes the pressure entirely.

## Go handling

Go's net package wraps the kernel error in a net.OpError, so the errno is reached through errors.As and then errors.Is. The snippet below matches the wrapped value and shows where a retry belongs. The retry should back off rather than loop, because the pool recovers only as old sockets expire.

```go
d := net.Dialer{Timeout: 3 * time.Second}
conn, err := d.Dial("tcp", "10.0.0.5:443")

var op *net.OpError
if errors.As(err, &op) && errors.Is(op.Err, syscall.EADDRNOTAVAIL) {
	// back off and retry; ports free up as TIME_WAIT expires
}
```

## Diagnosing from the host

Counting sockets by state tells whether churn is the cause. On a busy client, a large population in TIME_WAIT to a single destination points to connection churn. A single failing bind to a stale address points to configuration instead. Distinguishing the two prevents a long search through the wrong layer.

## Python note

socket.bind and socket.connect both raise OSError with this errno. A handler that retries connect should pause between attempts and give up after a bounded number of tries, reporting the address it was using so the cause is visible in the logs.

## Choosing the source address

When a client has several interfaces, the kernel picks a source address from the route it selects. A program that binds the local side explicitly takes that choice away, and if the bound address later disappears, the next connect fails with this errno. Leaving the local address unbound unless there is a real reason to pin it avoids the problem. When pinning is required, the program should re-check the address before each connection.

## Wildcards and deliberate binds

The wildcard address accepts any local address, and binding to it never produces this error. The trade-off is that the server accepts traffic on every interface, which may not be what the operator intended. Restricting a bind to one address is a deliberate security decision, and the code should document why it is done.
