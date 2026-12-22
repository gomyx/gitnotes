# ENOBUFS: no buffer space available (errno 55)

ENOBUFS means the kernel ran out of memory for network buffers at the moment of a call, which is a temporary shortage rather than a fault in the request itself.

## Values and wording

BSD-family numbering uses 55, with the message "No buffer space available". Linux uses 105 for the same symbolic name. Check the value on each host with the decoding script later in this note, rather than trusting a number copied from another machine.

## Where it shows up

Send-side calls are the usual source. send, sendto and sendmsg can fail while the system has no free buffers or socket buffer space for the packet. Socket creation can also fail when the system has run short of network resources. Reads are rarely affected in the same way, so a read that fails with this error would be a surprise worth investigating.

## Why it is usually short-lived

Buffers return to the pool as packets leave the host or as sockets close. A burst of writers, a large fan-out to many peers, or a slow receiver that lets queues grow can hold the pool down for a while. Waiting and retrying often works. Retrying in a tight loop does not, because each attempt competes with the traffic that caused the shortage.

## Retry wrapper

The wrapper below is a sketch for a sender process that exits nonzero on failure. Shell cannot see errno directly, so the sender must map ENOBUFS to a distinct exit code, here 75, and the script backs off only on that code.

```sh
#!/bin/sh
# Retry the sender with doubling delays, but only when it exits 75 (ENOBUFS mapped by the sender).
delay=0.05
attempt=0
while [ "$attempt" -lt 6 ]; do
    ./sender --target "$1"
    status=$?
    [ "$status" -ne 75 ] && exit "$status"
    sleep "$delay"
    delay=$(awk "BEGIN { print $delay * 2 }")
    attempt=$((attempt + 1))
done
exit 75
```

The waits add up to about three seconds, which suits a short burst. If the shortage lasts longer, the cause is the sender's rate, and lowering concurrency is the real fix. To decode a number on a given host, run `python3 -I -c 'import os,sys; print(os.strerror(int(sys.argv[1])))' 55`, which prints the local text for that errno.

## Measuring the pressure

On Linux, /proc/net/sockstat reports how much memory the TCP and UDP sockets hold. A steady climb before the errors start is the signature of a sender that outruns the network or its peers. On the BSD side, netstat with the memory option shows the network buffer counters. Read those figures next to the sender's own send rate, because the error tells you that the pool is empty but not what emptied it.

## Deciding how to slow down

Backoff alone does not cure the shortage when a sender keeps opening new flows. Cap the number of concurrent sockets, reuse connections instead of opening one per message, and pace bulk transfers with a token bucket sized to the link. A sender that bounds its own queue will see the error rarely, and when it does see it, the wrapper above only has to ride out a short spike.


ENOBUFS does not mean the peer is slow, and it does not mean the request was malformed. In the usual case the failed call has queued nothing, so the caller should resend the same buffer. Stream sockets can accept part of a write before failing, though, so check the return value to see how many bytes went out before the error, and resume from that offset instead of from the start.
 Record the attempt count in the same log line as the failure, so a run of retries reads as one event rather than several unrelated ones.
