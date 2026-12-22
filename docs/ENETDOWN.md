# ENETDOWN (Network is down, errno 50)

ENETDOWN reports that the local network interface a socket depends on is not operational.

## Values

The value is 50 on macOS and 100 on Linux. The error describes the local side of the path. It says the interface cannot carry traffic at the moment of the call, which is different from a remote host being unreachable. Programs that see it usually have a working network configuration on paper, and the interface has dropped out of service underneath them.

## Causes

The interface may be administratively down, which happens when an operator or a script disables it. Loss of carrier is another cause: a cable pulled, a wireless association dropped, or a virtual adapter whose backing link went away. VPN tunnel interfaces are frequent sources, because a tunnel that closes takes its interface down, and sockets bound to that interface start failing until a new one appears.

Removal can be as sudden as a rename. An interface that disappears while a socket is bound to it gives the socket an unusable path, and the next send reports this error. A restart of the affected service usually restores function, since it binds to whichever interface exists at that point.

## Watching link state

Applications that depend on a specific interface should observe its state rather than discover failure one send at a time. On Linux, the kernel publishes link changes through netlink, and most event libraries expose them. On macOS, the SystemConfiguration framework reports network reachability and interface changes. Either source lets the program pause work, close stale sockets, and resume cleanly when the link returns.

The shell check below asks Linux which interface carries the default route and shows its current state. The default route is a practical proxy for the interface most traffic uses, so a down state there explains most ENETDOWN reports.

```sh
# Linux: find the device holding the default route and show its state
dev=$(ip route show default | awk '{print $5; exit}')
ip -br link show "$dev"
```

On macOS, ifconfig prints the status line for each interface, and an inactive state corresponds to the same condition.

## Handling in the application

Treat ENETDOWN as transient. Retry with exponential backoff and a ceiling, and keep the retry budget visible in the logs so an outage is measurable. Do not spin on the error, since a down interface will not come up because a program asked it to. Reconnect only after the interface reports up, or after a backoff interval has passed.

Pending data deserves a decision. Some systems buffer writes in the socket until the interface returns, while others discard them. A protocol that cannot tolerate loss should carry its own acknowledgements and retransmit on reconnect, rather than trusting the kernel buffer to survive the outage.

## Testing the path

Simulating the condition is straightforward on a test machine. Bringing the interface down with the operating system's tools and watching the program's reaction verifies the backoff logic, the cleanup of stale sockets, and the recovery when the link returns. Including that step in the test plan catches bugs that unit tests with mocked sockets cannot reach.

## Recovery after the interface returns

When the interface comes back, sockets that were bound to its old state may remain unusable. Closing them and reconnecting is more reliable than waiting for old descriptors to recover. A short delay after the link reports up gives address configuration time to settle, because a link can show as up before its address and route are installed.

## Telling this apart from a remote outage

A remote host that stops answering produces timeouts, not this error. Keeping the two conditions separate in the logs points the operator at the right machine: the local host when ENETDOWN appears, and the remote path or peer when the failure is a timeout.
