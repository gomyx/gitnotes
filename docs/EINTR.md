# EINTR: Interrupted system call

EINTR is errno value 4, which a blocking system call reports when a signal handler ran during the wait and the call was stopped before completing its work.

## Which calls report it

Calls that can block for a long time are the ones that return this value. Reads from pipes, sockets, and terminals can be interrupted while they wait for data. Waiting calls such as waitpid, the select and poll family, and sleep-style pauses also stop early. Writes can return it when they have made no progress yet. A call that has already transferred some bytes usually returns the count instead, so programs must handle both a partial result and a bare failure.

## Why a signal causes it

The kernel does not resume a blocked call automatically after a handler has run unless the handler was installed with the restart flag. When the flag is absent, the call returns -1 with errno set to EINTR, and the caller decides what to do. Whether the flag applies depends on the call: some calls restart transparently, while others, including the multiplexing waits and nanosleep, never restart and always report the interruption.

## Retry loop in C

The standard response is to repeat the call while the failure is this errno. The helper below does that for read, and it returns the bytes read or a genuine error. The same shape works for write and for waitpid.

```c
#include <errno.h>
#include <unistd.h>

ssize_t read_retry(int fd, void *buf, size_t len) {
    ssize_t n;
    do {
        n = read(fd, buf, len);
    } while (n == -1 && errno == EINTR);
    return n;
}
```

The loop must read errno only after a failed return, since a successful call leaves the variable with whatever value it held before. Writing the condition in this order keeps the check honest.

## Behaviour in Python

Since version 3.5, Python retries system calls that fail with this value on its own, as described in the language's standard library notes. The retry is skipped only when the signal handler raises an exception, in which case that exception propagates to the caller. A program therefore rarely needs its own loop, but it does need to understand that a handler which raises will stop the wait.

## Choosing the restart behaviour

Installing handlers with the restart flag removes most of the need for retry loops, because the kernel then resumes the interrupted call. The trade-off is that the flag does not cover every call, so a program still needs a retry path for the ones that ignore it. Writing the retry logic once, in a small wrapper, is more dependable than sprinkling the checks through the codebase.

Testing the retry path deserves attention, because it is easy to leave untested. A simple harness can install a handler that does nothing, arm a timer that fires repeatedly, and run the wrapped call over a slow pipe. Confirming that the data arrives intact, with no duplicated bytes and no dropped ones, verifies the loop. Running the same harness with the restart flag enabled shows which calls the kernel resumes on its own, which helps decide where the wrapper is truly needed.

Tools that read large inputs from pipes benefit most from the wrapper. Without it, a single stray signal during a long transfer can abort a job that was otherwise healthy, and the failure looks random to anyone reading the logs afterward.

A signal that arrives while the program is idle in a wait usually causes no lasting harm once the retry is in place. The harm comes from code that treats the first failure as fatal, so auditing for bare failure checks on blocking calls is often the most useful review step.
