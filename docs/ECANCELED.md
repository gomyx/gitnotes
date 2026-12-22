# ECANCELED: an asynchronous operation was cancelled before it finished

ECANCELED is the errno value that reports an asynchronous request was cancelled by a caller or by the system before the work completed, so no result is available.

## Number and name

On macOS the constant is 89 with the text "Operation canceled". On x86-64 Linux the same name exists with the value 125, and the number 89 there is EDESTADDRREQ, a destination address was required. Because the Linux and macOS numbers differ and the symbol exists on both, always compare against the symbol. Hard-coded integers in logs will mislead anyone reading them on the other system.

## Where it is returned

The POSIX asynchronous I/O interface uses this value. After aio_cancel() is called, the status of a request can be queried with aio_error(), and a cancelled request reports ECANCELED there. The same value can come from timers and from kernel subsystems that cancel pending work when a resource is closed. The cancellation is normal behaviour, so an application that asked for it should treat the value as the expected outcome.

## Typical situations

- A program cancels a batch of reads when the user closes a document.
- A timeout fires and the code cancels the pending request to free its buffer.
- A file descriptor is closed while requests against it are still queued.

A request that completed before the cancellation returns its normal result, so checking the status before assuming cancellation is worthwhile.

## Asynchronous reads in C

The sketch below starts a read, cancels it, and then distinguishes between a request that was cancelled and one that finished first:

```c
#include <aio.h>
#include <errno.h>
#include <stdio.h>
#include <string.h>

void read_then_cancel(int fd, char *buf, size_t len) {
    struct aiocb cb;
    memset(&cb, 0, sizeof cb);
    cb.aio_fildes = fd;
    cb.aio_buf = buf;
    cb.aio_nbytes = len;
    aio_read(&cb);
    aio_cancel(fd, &cb);
    if (aio_error(&cb) == ECANCELED)
        printf("request cancelled before completion\n");
}
```

The guard around the comparison is not needed here, because the symbol is defined on both systems. The example omits error handling for brevity.

## Handling it in Python

Python does not expose POSIX asynchronous I/O directly, so ECANCELED usually arrives through an extension module or through the asyncio layer. Where it reaches OSError, compare the errno attribute with errno.ECANCELED. In asyncio, a cancelled task raises CancelledError rather than an OSError, so the handler for that case is separate.

## Practical advice

Record cancellation as an intentional event rather than a failure. Logging it at debug level keeps real errors visible, and it avoids alarms for a cancellation the program requested itself.

## Collecting the result

After a request reports completion, aio_return() must be called once to release the request's resources and obtain its byte count. Calling it on a request that was cancelled returns an error that matches the cancelled status, and the buffer is not usable. A program that tracks outstanding requests should record each one, call aio_error() until it stops reporting in-progress, and then call aio_return() exactly once. Skipping the final call leaks the control block.

## Cancelling in bulk

A program that cancels many requests at once, such as when a window closes, should cancel per descriptor and then drain each request's status. Draining keeps the bookkeeping correct, because a request whose cancellation raced with completion still needs its final status read. Setting a flag that the completion handler checks gives the same effect in code that already runs on the completion path, and it avoids a second code path for the cancelled case.
