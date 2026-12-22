# ENOSR: Out of STREAMS resources

ENOSR is the error a STREAMS-based driver returns when the kernel has run out of the internal buffers, message blocks, or queue structures it needs to satisfy a request.

The value is 98 on macOS, where the strerror text is "No STREAM resources". Linux defines the value as 63 with the text "Out of streams resources". Current Linux kernels rarely produce it, so the sections below focus on the macOS meaning and on how a caller should react to it.

## Where the pressure comes from

STREAMS allocates small message blocks from a shared pool. A single busy descriptor can exhaust its share, and the pool can also run dry when many streams are active at once. The error is therefore a capacity signal: the request was valid, and it failed because the kernel had no spare structure to hold it.

A caller usually cannot fix the pool directly. What it can do is reduce how many messages it has in flight, close streams it no longer needs, and pace its writes so the queue drains. A process that opens a stream per request and never closes the old ones is the most common way to reach this limit.

## Reading the error from a call

ENOSR is typically returned from a call that queues a message, such as a write or a putmsg-style request. Because the failure is about capacity rather than content, the data the caller tried to send is still valid, and the caller can resend it once the queue has room.

The safest pattern is to back off and retry a limited number of times, then report the condition. A tight retry loop without a pause simply keeps the pool full, so the retry needs either a sleep or a wait for writability.

## Handling it in Python

Python raises `OSError` with `errno.ENOSR` when the platform defines the symbol, which is the case on macOS. The helper below retries a write with a short delay and gives up after a fixed number of attempts. It uses the standard `os.write` call, so the same code works on any descriptor.

```python
import errno
import os
import time

def write_with_backoff(fd, data, attempts=5, delay=0.05):
    for i in range(attempts):
        try:
            return os.write(fd, data)
        except OSError as e:
            if e.errno != errno.ENOSR or i == attempts - 1:
                raise
            time.sleep(delay * (2 ** i))
```


## Practical checks

When the error appears under load, count the open descriptors that carry streams and compare that count with the number of requests in progress. A mismatch points at a leak. Log the file descriptor number with each failure so the owner of the leaking stream can be found. On Linux, the same symptom is rare enough that a report of ENOSR there is worth checking against the kernel version and the driver's documentation.

## Mistakes to avoid

Treating ENOSR as a permanent failure of the device is the first mistake; it usually clears once in-flight work drains. Retrying without delay is the second, because it keeps the pool saturated. The third is assuming the value means the system is out of memory, which can be a different condition with a different errno.

## Choosing where to fix it

If the same process reports ENOSR under light load, look for a leak first, because a pool that is merely busy recovers on its own while a leaked stream never does. Adding retries to a leaking program only delays the failure and makes its cause harder to see in the logs.

Keep the retry budget in one place in the code. Scattering separate retry counts across several call sites makes it hard to tell, during an incident, how long a single request can block a worker.
