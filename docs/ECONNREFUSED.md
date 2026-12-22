# ECONNREFUSED: connection refused (errno 61)

ECONNREFUSED is what a connect call reports when the destination host answered with a reset because nothing is listening on the requested port.

## Values

BSD-family systems give 61, with the message "Connection refused". Linux uses 111 for the same symbolic name. Python raises ConnectionRefusedError, a subclass of OSError, so handlers can match the class without comparing numbers.

## What it tells you

A refusal means the packet reached a live host and that host explicitly rejected the connection. That differs from a timeout, where nothing came back at all. The usual causes are a service that is down, one bound to a different address or port than the client expects, or a process that has not started yet. Firewalls that drop packets produce timeouts instead of refusals, so a refusal shows that your packet got through to a machine that is up and reachable.

## Reading the listener on the server

A listener that exists on the wrong interface looks identical from the client, so check the server's bind address, not just the port number. On Linux, ss shows the address each listener holds, and the command below filters for one port. The BSD side has netstat with a similar listing.

```sh
ss -ltn 'sport = :8080'
```

If the output shows 127.0.0.1:8080 while the client connects to a LAN address, the service is bound to loopback and no remote client can reach it. Changing the bind address to the right interface, or to all interfaces when that is what you intend, fixes the refusal without touching the client.

## Retrying during startup

A service that is restarting produces refusals for a few seconds. A retry loop with backoff and a fixed cap handles that well, and it should retry only on refusal. Other errors, such as a name that does not resolve, need a different response and should not be retried on the same schedule.

## Things to check

Verify the port in the client configuration, the bind address on the server, and whether a container or a port forward maps the port the way you expect. A port that changed in one config file but not another is the most common cause of a refusal after a deployment. Compare the two values side by side before changing anything else.


A refusal that lasts beyond the normal restart window means the service is not coming back on its own. Stop retrying after a bounded number of attempts, surface the address and port in the error, and let an operator or an orchestrator act on it. Silent retries forever make the outage look like slowness to everyone upstream.

## Refusal versus a silent drop

A firewall can produce either result, and the difference is useful. A rule that rejects traffic with a port-unreachable reply makes the client see a refusal right away. A rule that drops the packet silently leaves the client waiting until its own timeout fires, which surfaces as ETIMEDOUT instead. If you change a firewall rule and the symptom changes from one error to the other, the rule has moved from reject to drop or back again.


A connected UDP socket can also return this error from a later send or recv. When the destination answers a datagram with an ICMP port-unreachable message, the kernel reports it on the next call against that socket. The datagram itself was lost, and the socket has no persistent failure state, so the caller can keep using it after handling the error. Treat it as a signal that the listener is gone, not as a reason to discard the socket.
