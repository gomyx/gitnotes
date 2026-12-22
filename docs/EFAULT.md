# EFAULT: Bad address (errno 14)

EFAULT tells the caller that a pointer it passed to a system call refers to memory outside the address space the process may access, so the kernel could not read from or write to it.

## How the kernel reports it

Many system calls take pointers: `read` and `write` take buffers, `stat` and `fstat` take output structures, `getdents` takes a directory buffer, and `execve` takes argument vectors. When the kernel copies data across the user/kernel boundary with a helper such as `copy_from_user` or `copy_to_user` and the copy faults, the call returns -1 with errno set to EFAULT. The kernel does not kill the process for this; it returns the error and leaves the rest of the program running.

Some calls also fail with EFAULT when a pointer is outside the process's mapped range even though the pointer value looks plausible. A common case is a buffer whose length extends past the end of a mapping, so the kernel faults on the last few bytes rather than the first.

On macOS and the BSDs the same numeric value appears for the same class of problem, usually from `read`, `write`, or `ioctl`.

## Typical causes in C programs

- A pointer to a stack or heap object that has already been freed or has gone out of scope.
- A buffer length larger than the allocation it refers to, often from an arithmetic error or an unchecked length taken from input.
- An uninitialised pointer variable that happens to hold a garbage value.
- Passing a `NULL` pointer where the call requires a valid buffer. Some calls accept NULL in specific arguments only.
- Casting between incompatible structure types so that a field is read from the wrong offset.

Many of these are invisible at compile time, but a sanitizer usually finds the root cause faster than reading the errno. Build with `-fsanitize=address` and rerun the failing path.

## A defensive wrapper in C

Retrying an EFAULT never helps, because the pointer is still wrong. Do not treat it like EINTR. Instead, validate sizes before the call and report the failure with the address and length, which makes the bug reproducible.

```c
#include <errno.h>
#include <stddef.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

ssize_t checked_write(int fd, const void *buf, size_t len)
{
    if (buf == NULL && len != 0) {
        errno = EFAULT;
        return -1;
    }
    ssize_t n = write(fd, buf, len);
    if (n < 0 && errno == EFAULT) {
        fprintf(stderr, "write(fd=%d, buf=%p, len=%zu): %s\n",
                fd, buf, len, strerror(errno));
    }
    return n;
}
```

The explicit NULL check catches the most common mistake before the kernel sees it.

## Diagnosing a crash-free EFAULT

Because the process keeps running, the bad call may go unnoticed while it silently returns short data. Look for `write` return values that are smaller than requested and for error paths that never print anything. Strace shows the failing call with its arguments on Linux, and it makes the pointer and length values visible without changing the program.

## Buffers that change under a call

A multithreaded program can produce EFAULT even when its own pointer logic is sound. If one thread calls `munmap` on a region while another thread is in the middle of a `read` into that region, the kernel's copy hits unmapped memory and the call fails with this errno. The pointer was valid when the call began and was invalid by the time the copy ran. The remedy is to keep a buffer's lifetime longer than any call that uses it, and to coordinate frees with the threads that issue I/O.

## Relation to signals

A plain memory access through an invalid pointer in user code raises SIGSEGV or SIGBUS, not EFAULT. EFAULT only appears when the bad pointer is passed to the kernel. If your program is crashing rather than receiving an error return, the problem is probably a direct dereference in user code, and the errno value is a distraction.
