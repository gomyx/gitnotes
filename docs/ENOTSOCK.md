# ENOTSOCK (Socket operation on non-socket, errno 38)

ENOTSOCK appears when a socket-only system call is handed a descriptor that refers to a file, pipe, terminal, or other non-socket object.

## Values

The code is 38 on macOS and 88 on Linux. The message wording is the same across both systems, which helps when the error shows up in logs from mixed fleets. The name points at the mismatch: the operation wanted a socket, and the descriptor was something else.

## How the descriptor goes wrong

Descriptor numbers are recycled. When a file is closed, its number becomes the lowest free value, so the next open may land on it. A program that caches an integer for a socket, closes the socket by mistake, then opens a log file will later call send on the log's descriptor and receive ENOTSOCK. The bug is in the bookkeeping, not in the system call.

Inheritance produces the same result. A child process started with fork and exec keeps every descriptor that lacks FD_CLOEXEC, so a pipe end can land where the parent expected a socket. Calls such as recv, send, bind, getsockopt, and getpeername then fail. The same happens when a library passes a descriptor that was never a socket to a function documented as taking one.

## Finding the bad descriptor

On Linux, /proc records what each descriptor points to. Listing the descriptors of a process and removing the socket entries leaves only the ones that are not sockets:

```sh
ls -l /proc/"$PID"/fd | grep -v socket
```

On macOS, lsof lists each descriptor with its type. Look for the descriptor number from the failing call, then check its type column. The lsof command is also the quickest way to see whether a descriptor was inherited.

Beware of a separate test. The shell's -S test and the S_ISSOCK macro answer different questions. A path like /tmp/app.sock is a socket file in the filesystem, while the errno concerns a descriptor. A descriptor can refer to a socket even when no path exists, such as a connected stream from accept.

## Checking before the call in C

Use fstat on the descriptor and test S_ISSOCK on st_mode before handing it to a socket function. The check costs one system call and turns a confusing failure into an immediate, labelled one.

```c
#include <sys/stat.h>
#include <errno.h>

int ensure_socket(int fd)
{
    struct stat st;
    if (fstat(fd, &st) < 0)
        return -1;
    if (!S_ISSOCK(st.st_mode)) {
        errno = ENOTSOCK;
        return -1;
    }
    return 0;
}
```

## Python notes

socket.socket(fileno=fd) wraps a descriptor without checking its type in every version, so the failure can surface later, at the first recv or send. Calling os.fstat and stat.S_ISSOCK on the descriptor before wrapping it gives a clear error at the right place. Fixing the bookkeeping that closed the socket is the lasting repair; the check only narrows the search.

## Double close and ownership

The most frequent route to this error in C is a descriptor that two owners both believe they hold. One module closes it, the other keeps using the number, and the number has meanwhile been reused for something else. A rule that each descriptor has exactly one owner, recorded where it is opened, prevents the situation. Wrapping the descriptor in a small struct that carries its kind, and clearing the field after close, makes stale uses visible in review.

Libraries that accept a descriptor and also close it on error are a particular hazard. After a failed call, the caller may not know whether the descriptor is still open. Reading the library's ownership rules for both success and failure paths resolves the question before the first bug report arrives.

## Pipes that look like sockets

Pipes created with pipe() are not sockets, so handing their ends to a socket API fails with this error even when the logic is sound. Programs that run helper processes and then try to reuse a pipe end as a network channel should use socketpair with a Unix-domain type when they need bidirectional message passing, which yields a socket from the start.

## Auditing a running program

Listing the open descriptors while the program runs, as shown earlier, is the fastest way to confirm what each number refers to. Comparing that list with the program's own record of which descriptors it opened quickly reveals the one that was closed or replaced without its bookkeeping being updated.
