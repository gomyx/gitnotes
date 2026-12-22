# EDEADLK: Resource deadlock avoided

EDEADLK is errno value 11, returned when the kernel detects that granting a requested lock would create a cycle of waiting processes, and it refuses the request instead of letting the group hang.

## Where it is returned

The error is produced by blocking record-lock requests made through fcntl with the F_SETLKW command. Such a request waits until the lock becomes available, so the kernel checks the proposed wait against the existing lock holders. If the wait would close a loop, with each process waiting on a lock held by the next, the kernel fails the newest request with this value. Nonblocking lock attempts report contention through a different error, so this value is specific to the waiting form.

## Record locks and cycles

Consider two processes that each hold a lock on one region of a file and then request the region held by the other. Neither can proceed, and the kernel would otherwise keep both waiting forever. Detecting the cycle at the moment the second request arrives lets one of them back off. The result is that the program which receives the error must act, typically by releasing what it holds, because the lock it wants will never be granted while it keeps its own.

## Recovery options

A program that receives this value has several reasonable responses. It can release every lock it currently holds, wait a short random interval, and try again, which breaks the symmetry that caused the cycle. It can acquire locks in a fixed global order everywhere in the program, which prevents cycles from forming at all. It can also give up and report the conflict to the caller. Choosing between these depends on how often the conflict happens and whether the work can be safely retried.

## Retry pattern in C

The fragment below sets up a write lock over a byte range and reports the deadlock case separately. The comment marks where a real program would release its other locks before trying again, since holding them is what keeps the cycle alive.

```c
#include <errno.h>
#include <fcntl.h>
#include <unistd.h>

int lock_range(int fd, off_t start, off_t len) {
    struct flock fl = {0};
    fl.l_type = F_WRLCK;
    fl.l_whence = SEEK_SET;
    fl.l_start = start;
    fl.l_len = len;

    if (fcntl(fd, F_SETLKW, &fl) == -1) {
        if (errno == EDEADLK) {
            /* Release locks held elsewhere, then retry later. */
        }
        return -1;
    }
    return 0;
}
```

The function returns the failure to its caller rather than looping, because the caller owns the rest of the lock set and is the only party able to release it.

## Keeping lock scopes small

Most deadlocks come from holding locks for longer than necessary, or from taking them in differing orders in different functions. Narrowing each lock to the smallest range that the operation touches, and releasing it as soon as the work is complete, reduces the window in which a cycle can form. Reviewing lock acquisition order during code review catches the remaining cases before they appear in production logs.

Documentation for a locking module should list the order in which its locks may be taken. A short table in the module header, updated whenever a new lock is introduced, gives reviewers a fixed reference. Without one, the order tends to drift until two code paths disagree.

A lock that is held only briefly rarely takes part in a cycle, so keeping critical sections short is the simplest protection available. Long operations that must hold several locks deserve a separate review, because they are where the cycles usually form.
