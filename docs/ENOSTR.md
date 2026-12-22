# ENOSTR: Device not a STREAM

ENOSTR is returned when a call that needs a STREAMS device is made on a descriptor that is an ordinary file, socket, or other object with no stream attached to it.

The value is 99 on macOS and 60 on Linux, where the text reads "Device not a stream". The name is the stable part, so write comparisons against the symbol rather than the number.

## The condition in plain terms

A STREAMS device is a descriptor with a stack of modules attached, usually for terminal line discipline or a network protocol. Calls such as `putmsg`, `getmsg`, and the STREAMS ioctl commands expect that stack to exist. When the descriptor is a regular file or a plain socket, there is no stack, and the kernel reports ENOSTR rather than guessing what the caller meant.

The error is a mismatch between the operation and the object. It is not a transient problem, and it will recur on every call with the same descriptor.

## Why macOS programs see it

macOS has no System V STREAMS subsystem in the form that the POSIX text describes. The symbol exists so that code compiles, and a normal file or socket operation does not produce ENOSTR. When a macOS program does report it, the likely cause is a library that expects a STREAMS-style interface and has been built against a header that defines the name, or a call that was ported from another system and kept its STREAMS assumption.

On Linux the same situation arises when a program uses STREAMS ioctls on a descriptor that is not a terminal or a device with a stream. The fix there is to check the descriptor type before issuing the call.

## Checking the descriptor first

The most reliable approach is to test the descriptor's type before calling any STREAMS-specific operation. A failed test is cheap, and it lets the program choose another path instead of relying on an error that arrives later.

```c
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <sys/stat.h>
#include <unistd.h>

int is_character_device(int fd) {
    struct stat st;
    if (fstat(fd, &st) != 0) return -1;
    return S_ISCHR(st.st_mode) ? 1 : 0;
}

void report_stream_error(int fd) {
    if (!is_character_device(fd)) {
        fprintf(stderr, "fd %d is not a device: %s\n", fd, strerror(ENOSTR));
    }
}
```

A character device is not guaranteed to carry a stream, so the check narrows the cases rather than proving support. The message text comes from `strerror`, which keeps the output in the platform's own wording.

## Handling it in the program

Use ENOSTR as a signal to choose a different code path. Fall back to `read` and `write` for plain descriptors, or to the socket API for network endpoints. Do not wrap the STREAMS call in a retry, since the descriptor will not change.

Log the descriptor's type along with the call name. The combination makes it obvious that the caller passed the wrong kind of object, which is the usual root cause.

## Mistakes to avoid

Treating ENOSTR as a temporary failure wastes time. Another common mistake is opening a path with the wrong flags and then wondering why a terminal-specific call fails on a regular file. The third is copying a STREAMS example from older documentation into a program that runs only on modern systems, where the call has no meaningful target.

## Descriptors inherited across exec

A descriptor that was a stream in a parent process keeps its type after `fork` and `exec`, so a child that receives it inherits the same ENOSTR behavior. When a program passes descriptors to helpers, record the type of each one before the handoff, because a mismatch discovered inside the helper is harder to trace back to the sender.
