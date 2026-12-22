# EHOSTUNREACH: no route to host (errno 65)

EHOSTUNREACH means the stack could not find a route to the destination, or a router on the way reported that it could not forward the packet, so the packet never reached the target.

## Values

BSD-family systems use 65, with the message "No route to host". Linux uses 113 for the same symbolic name. The wording is close across most systems, but the number is not, so compare against the symbolic name.

## Where it comes from

Local stacks return it from connect and send when the routing table has no entry for the destination and no default route exists. A router further along can also report it by sending an ICMP host-unreachable message back toward the sender. That message reaches the caller as the same errno, so the error can originate on the local machine or several hops away. The log line alone does not tell you which, and that ambiguity is the main reason the error is hard to chase.

## Telling local from remote

Check the local routing table first. If the destination matches a route, the local side has done its job, and the failure is downstream. The router that sent the ICMP message is then the next suspect, and a traceroute from the same host shows where the path stops. If the destination matches nothing, the problem is local: a missing default route, a VPN that dropped its routes, or an interface that lost its address. On the BSD side, `route -n get` shows the route the kernel would choose, and on Linux the matching command is `ip route get`.

## Handling it in C

Code should keep this failure separate from a timeout, because the remedy is different. A routing error needs a network change or an operator, while a timeout may only need more time. The example checks the errno right after connect and reports the two cases differently.

```c
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>

int report_connect(int fd, const struct sockaddr *addr, socklen_t len)
{
    if (connect(fd, addr, len) == 0)
        return 0;
    if (errno == EHOSTUNREACH)
        fprintf(stderr, "no route: check the default gateway and VPN routes\n");
    else
        fprintf(stderr, "connect: %s\n", strerror(errno));
    return -1;
}
```

## Retry policy

A missing route rarely fixes itself within a few milliseconds. When a VPN or an interface is reconnecting, the route can return in a few seconds, so retry after a delay that matches that interval and stop after a bounded number of attempts. Keep the delays long enough that the retries do not simply repeat the same failed lookup a thousand times per minute.

## Health reporting

If the caller runs inside a service with a health check, report the instance as unhealthy rather than spinning in a retry loop. That lets the orchestrator move the work to a host that has a working path. A service that hides this error behind endless retries looks merely slow, and the operators spend time on the wrong component.


An ICMP host-unreachable reply carries the address of the router that sent it. Capturing traffic on the sending host shows that reply and its source address, and the source is the hop that refused the packet. That single address usually tells you which routing table to inspect next, which is far faster than working through the path one hop at a time.


Log the destination, the attempt number, and the delay used before each retry. When the route returns, the log then shows how long the outage lasted and which retry finally succeeded, which is the evidence needed to choose a better delay next time.
