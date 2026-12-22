# EADDRINUSE (Address already in use, errno 48)

EADDRINUSE is returned by bind() when the local address and port pair is already claimed by another socket that the kernel will not share.

## Values

The value is 48 on macOS and 98 on Linux. The message is the same on both systems, and the name is the one to test. The error appears during bind(), and a bind is also issued implicitly by connect() on some sockets, although servers meet it far more often than clients.

## Who holds the address

Another process may be listening on the port. Another socket in the same process may have bound it earlier, which is common in programs that create a listener in a helper and again in the main path. A socket that a previous run left behind in the TIME_WAIT state also occupies the pair, because the kernel keeps the tuple reserved until the wait expires. This last case is the one people most often misdiagnose, since nothing appears to be running.

On Linux and macOS alike, lsof reports the owner of a listening port. Running it with the TCP port and the LISTEN state shows the process to stop or reconfigure.

## Reuse options

SO_REUSEADDR allows bind() to succeed while old connections in TIME_WAIT still reference the port. It is the standard setting for a restarted server, and servers should set it before calling bind. It does not let two live listeners share the same address on the same port for TCP, so it cannot be used to run two copies of a server side by side.

SO_REUSEPORT lets several sockets bind the same port, which some designs use to spread accepts across workers. Both systems offer it, but the behaviour is not identical: the rules for which socket receives a connection, and for how the option interacts with the owner's user ID, differ. Test the chosen design on the target system rather than assuming it works the same way everywhere.

## C server bind

Set the option between socket and bind, since it has no effect afterward. Check the bind return value and act on EADDRINUSE by reporting the port and exiting, or by retrying after a delay when the previous instance is expected to release it.

```c
int one = 1;
setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
if (bind(fd, (struct sockaddr *)&addr, sizeof addr) < 0) {
    if (errno == EADDRINUSE)
        fprintf(stderr, "port %d is held by another listener\n", port);
    return -1;
}
```

## Python handling

socket.bind raises OSError with errno EADDRINUSE. Python sockets do not set SO_REUSEADDR by default for servers, so set it explicitly before bind when restarts are expected. A retry loop with a short sleep and a fixed attempt limit covers the case where the previous process is still shutting down, and it reports the final failure with the port number so the operator can act on it.

## Port zero

Binding to port 0 asks the kernel to pick a free ephemeral port. After bind, getsockname reports the port that was chosen. Tests and tools that only need a free port use this approach, which avoids collisions between parallel runs, because the kernel checks availability at the moment of the bind. It does not help a server that must listen on a known port, but it is the right tool whenever the number itself is unimportant.

## Descriptors inherited by children

A listening socket holds the address for as long as it stays open. A server that forks workers must close the listening descriptor in each child that does not need it, or a crashed parent leaves a child holding the port. The port then stays busy until that child exits, which produces this error on the next start even though no visible process is serving.

## Detecting a stale owner

A pid file or lock file is a reasonable way to detect a previous instance, and it lets the new process decide whether to wait or refuse. Checking that the recorded process still exists before trusting the file avoids both false alarms and a second instance starting against a live first one.
