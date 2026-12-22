# ENETUNREACH (Network is unreachable, errno 51)

ENETUNREACH means the local routing table has no path to the destination network.

## Values

The value is 51 on macOS and 101 on Linux. The error is decided locally, by the kernel's route lookup, before any packet leaves the host. That distinction matters for diagnosis: the failure is about the absence of a route, not about the remote host refusing or failing to answer.

## Route lookup and its failures

When a socket connects or sends, the kernel searches the routing table for the destination address. The most specific matching route wins, and the default route catches everything else. If no route matches, the call fails with this error. A missing default route is the most common reason, because a host with no gateway configured can reach its own subnet and nothing beyond it.

Routes disappear for ordinary reasons. A VPN client that restores the original configuration on disconnect may remove the routes it added. A DHCP renewal that returns no gateway strips the default route. A hand-edited table with a typo in the gateway can leave a destination without a usable path. In each case the program sees the same errno, even though the causes differ.

## Reading the route

The kernel's own answer is the quickest diagnostic. Asking for the route to the failing destination shows whether one exists and which interface it uses. On Linux, ip route get reports the decision for a given address. On macOS, route get does the same job. The example below asks for the route to a documentation address, which is useful for confirming the default path without depending on a specific real host.

```sh
# Linux: show the route chosen for a destination
ip route get 192.0.2.1

# macOS equivalent
route -n get 192.0.2.1
```

If the output names an interface and a gateway, the route exists and the failure lies elsewhere. If the command reports that no route is available, the table is the problem.

## Retry behaviour

ENETUNREACH is often a state rather than a permanent condition. A laptop that loses its network while a backup runs will recover once the route returns. A retry loop with exponential backoff and a finite limit fits that pattern, and it should log each attempt with the destination so the operator sees the outage clearly. Retrying as fast as possible wastes resources and produces no benefit while the table is empty.

## Python sketch

The helper below wraps socket.create_connection in a backoff loop. Only ENETUNREACH is retried, so other errors such as ECONNREFUSED surface immediately. The final attempt re-raises the original exception, which keeps the traceback intact for the caller.

```python
import errno
import socket
import time

def connect_with_backoff(addr, tries=5):
    delay = 0.5
    for attempt in range(tries):
        try:
            return socket.create_connection(addr, timeout=5)
        except OSError as exc:
            if exc.errno != errno.ENETUNREACH or attempt == tries - 1:
                raise
            time.sleep(delay)
            delay *= 2
```

## Scope of the error

Remember that ENETUNREACH is local. A timeout or a refused connection from a remote host is a different condition and needs a different response. Keeping the handling for each errno separate prevents a retry policy meant for a missing route from hammering a server that is merely down.

## Policy routing

Systems with several routing tables can hold a route for the destination in one table and none in the table the socket uses. The lookup then fails even though a route exists elsewhere. Checking the table that applies to the source address, rather than only the main table, explains failures that look impossible from the default view. Route tools show the table in use when asked explicitly.
