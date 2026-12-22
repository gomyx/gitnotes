# EAGAIN (Resource temporarily unavailable, errno 35)

EAGAIN tells the caller that the requested operation would have to block, and the descriptor was marked nonblocking so the call returned immediately instead.

## Two names, one meaning

macOS assigns EAGAIN the value 35. Linux assigns it 11. Both systems define EWOULDBLOCK as the same number as EAGAIN, so code that tests either name works on both. The message text is the same too, which makes the error easy to mistake for a transient resource shortage. In most cases it is simply the nonblocking contract doing its job: the kernel had nothing to give, or no room to take the data, and asks the caller to try later.

## Where it appears

Any descriptor opened with O_NONBLOCK, or any call made with MSG_DONTWAIT, can return EAGAIN. Reads from an empty pipe or socket, writes to a full pipe or a socket whose send buffer is exhausted, and accept() on a listening socket with no pending connection all produce it. Non-socket cases exist as well. POSIX lets fork() fail with EAGAIN when the process limit is reached, and pthread_create() can fail the same way when thread resources run out. Those failures are not about nonblocking I/O and do not go away by waiting on a descriptor, so retrying them requires backoff or a lower load.

## Waiting instead of spinning

The correct response to a nonblocking EAGAIN is to wait until the descriptor is ready, then retry. Spinning in a tight loop burns CPU and gains nothing. The wait can use poll, select, epoll on Linux, or kqueue on macOS. A timeout keeps the loop responsive to shutdown.

The following Python sketch reads from a nonblocking socket and waits with select when the kernel reports that no data is available.

```python
import select
import socket

def recv_some(sock: socket.socket, bufsize: int = 4096) -> bytes:
    sock.setblocking(False)
    while True:
        try:
            return sock.recv(bufsize)
        except BlockingIOError:
            select.select([sock], [], [], 5.0)
```

## Python details

CPython maps EAGAIN, EWOULDBLOCK, EALREADY, and EINPROGRESS to BlockingIOError, so an except clause on that class covers the nonblocking case without checking errno. Sockets created with a timeout behave differently: Python implements the timeout by waiting internally, so the caller sees TimeoutError rather than BlockingIOError when the deadline passes. Mixing the two models on one socket is a common source of confusion, so choose one before writing the loop.

## C callers

In C, test errno against EAGAIN or EWOULDBLOCK after a failed read or write, not against the return value alone, because a short write returns a positive count without any error. A read that returns zero means end of file, not an empty buffer, and must not be treated as EAGAIN.

## Files and other descriptors

Regular files on Linux and macOS do not normally return EAGAIN from read or write, because O_NONBLOCK has no effect on ordinary file I/O. The usual exception is locking. POSIX allows a nonblocking record-lock request that conflicts with an existing lock to fail with either EACCES or EAGAIN, and Linux returns EAGAIN for fcntl F_SETLK in that case. A program that uses advisory locks should accept both values and treat either one as "held by someone else" rather than as a generic failure.

Terminal devices and some character devices also return EAGAIN when no input is ready and the descriptor is nonblocking. Timer, eventfd, and signalfd descriptors follow the same convention: a read with nothing pending returns EAGAIN in nonblocking mode.

## Logging without flooding

A nonblocking server can meet EAGAIN thousands of times a second under load. Counting occurrences per descriptor, instead of logging each one, keeps the log readable and still shows that the condition happens. A rate-limited message once a minute is usually enough to show that the event loop is saturated.

## Fork and thread limits

When EAGAIN comes from fork or thread creation, the retry belongs outside the event loop. Waiting for a descriptor does nothing for a full process table. A bounded backoff, a smaller worker pool, or a lower concurrency limit is the appropriate response, and the program should report the limit it hit rather than retrying forever.
