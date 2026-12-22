# ENOLINK: Link has been severed

ENOLINK says that the path to a file goes through a link to a remote machine, and that link has since been cut, so the object can no longer be reached from here.

The value is 97 on macOS, where the header lists it as reserved and nothing in ordinary use returns it. On Linux the value is 67 and the strerror text is "Link has been severed". Code that must behave the same on both systems should match on the symbol and treat the number as a platform detail.

## What it means in practice

A link in this sense is a remote connection that a client keeps open to a server, most often a network file system mount. When the server disappears, the transport breaks, or the mapping is torn down while a file is still in use, the kernel can report that the link is gone. The file itself may be perfectly healthy on the server; the client has simply lost its route to it.

That distinction matters for the response. A permission failure or a missing file is a statement about the object. ENOLINK is a statement about the route, so the right step is to reconnect and then reopen the file, not to check its permissions or contents.

## Recognizing it in logs

Because the error describes a broken route, it often appears together with other transport messages in the system log, such as a timeout or a reset on the same mount. Search the log for the mount point and the time of the first error. If the messages begin with a disconnect and end with ENOLINK on a later call, the disconnect is the cause.

On macOS, a reserved value showing up in a log is more likely to come from a third-party network file system driver than from the kernel itself. Check which driver handles the mount before drawing conclusions about the kernel.

## Handling it in C

A program that holds a file descriptor across a remote session should treat ENOLINK as a signal to close the descriptor, re-establish the mount, and open the file again. The example below does that once and then gives up, which avoids a loop that would hide a persistent outage.

```c
#include <errno.h>
#include <fcntl.h>
#include <unistd.h>

int reopen_on_link_loss(const char *path, int *fd, void (*remount)(void)) {
    if (*fd >= 0) {
        ssize_t r = write(*fd, "", 0);
        if (r < 0 && errno == ENOLINK) {
            close(*fd);
            *fd = -1;
            remount();
        }
    }
    if (*fd < 0) {
        *fd = open(path, O_RDWR);
        if (*fd < 0) return -1;
    }
    return 0;
}
```

The probe with a zero-length write is a cheap way to find out whether the descriptor still has a live route. It is not guaranteed on every file system, so a production version should use the operation the program actually needs.

## Checking the value from Python

Python exposes `errno.ENOLINK` where the platform defines it. Compare with the symbol, and do not assume the attribute exists on macOS builds. A portable check is `getattr(errno, "ENOLINK", None)`.

## Mistakes to avoid

Treating ENOLINK as a missing file leads to pointless searches, and retrying without reconnecting wastes time against a route that is still down. Another frequent error is keeping a stale descriptor open after the mount has been replaced, because the old descriptor points at a dead link and will keep reporting the same error.

## Sizing the reconnect delay

A reconnect after ENOLINK should wait long enough for the server to finish restarting, but not so long that the caller hangs. A short, growing delay with a fixed ceiling works well here, and the number of attempts should be logged so that a repeated outage is visible in the metrics rather than hidden inside a single long call.
