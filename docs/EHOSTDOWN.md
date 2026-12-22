# EHOSTDOWN: host is down (errno 64)

EHOSTDOWN is reported when the local stack has concluded that a remote host is down, which is a different situation from a host that simply fails to answer.

## Values

BSD-family numbering uses 64, with the message "Host is down". Linux uses 112 for the same symbolic name. Not every system reports this value in the same circumstances, so code should treat it as one of several host-level failures rather than as a reliable signal on every platform.

## How the stack reaches that conclusion

The error comes from the network layer when the local stack has a reason to mark the host as down, such as a failed neighbor resolution or an ICMP message that says the host is unavailable. That is a more specific decision than a missing route. When no route exists at all, the usual answer is EHOSTUNREACH. When a neighbor entry was tried and failed, EHOSTDOWN is the more likely answer. Both are host-level failures, so the two should be handled together in most programs and separated only in logs.

## Telling it apart from a timeout

A timeout means nothing answered before the deadline. A host-down error means the local stack made a decision after it tried. That decision usually arrives faster than a timeout would, so retry logic should not treat the two the same way. Wait longer for a timeout, since the peer may still be busy. For a host-down result, check whether the host is supposed to be up at all, because a machine that has been powered off will keep producing the same answer.

## Checking neighbor state

When a log shows this error on a local network, look at the neighbor table before you blame the remote service. On Linux, `ip neigh show` lists the entries and their states, and a FAILED entry for the target address confirms that resolution failed. On the BSD side, the arp command with its list option shows the same information. A missing or failed entry on the local segment usually means the host is off or unplugged, or that a VLAN or a switch port is misconfigured.

## Go handling

The check uses errors.Is on the syscall value, so it works through the wrapping that the net package adds. The helper returns whether a retry is worth attempting.

```go
package probe

import (
	"errors"
	"net"
	"syscall"
	"time"
)

// Dial connects to addr and reports whether a host-down failure is worth retrying later.
func Dial(addr string) (net.Conn, bool, error) {
	c, err := net.DialTimeout("tcp", addr, 3*time.Second)
	if err == nil {
		return c, false, nil
	}
	return nil, errors.Is(err, syscall.EHOSTDOWN), err
}
```

## Operating around it

Keep the retry count small, because long retry loops rarely help when a machine is simply down. Put the address in the error message so an operator can check the host's power and network state quickly. Avoid marking a whole service unavailable because one address reported this error, since other addresses behind the same name may still be up and answering.


Ping the address from the affected host, then from a second host on the same network segment. If both fail, the problem sits at the segment or at the target itself. If only the affected host fails, the trouble is in its own interface state or its neighbor table, and the fix belongs on that machine, not on the remote service.


Log the first time a host returns this error and the time it next succeeds. The gap between those two times is the outage length, and it tells you whether the host was rebooted, or whether a link came back on its own. Without both timestamps, every occurrence looks the same and the pattern across hosts stays hidden.
