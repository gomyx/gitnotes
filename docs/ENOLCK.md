# ENOLCK: no lock could be granted

ENOLCK is the errno value returned when the system cannot record a new file lock, either because the lock table is full or because the service that manages locks on a remote file system is unreachable.

## Value and name by system

macOS uses 77 with the text "No locks available". Linux numbers ENOLCK as 37 on x86-64, and that is the value a Linux program receives, so a hard-coded 77 would be wrong there. Always reference the symbol from the errno header. Both systems use the same name, so the code compiles on each without a guard.

## Calls that return it

The usual sources are fcntl() with F_SETLK or F_SETLKW, and the lock functions in the C library that are built on it. On a local file system the table of locks is finite, so exhausting it is rare on a desktop. The more common route is a network file system: a lock request is forwarded to a lock daemon on the server, and if that daemon is down or refuses service, the request fails with this errno. flock() on some network mounts can report the same condition.

## Typical causes

- A remote mount whose lock daemon has stopped, leaving every lock request without a reply.
- A process that opens and locks many files and never releases them.
- A system-wide limit on lock records reached by several busy programs at once.
- A mount made without the locking option, so the client refuses to take locks at all.

## Retrying in C

ENOLCK on a network mount can be temporary, for instance while the lock daemon restarts. A short bounded retry with a growing delay is reasonable. The loop below gives up after a few attempts and returns the real error to the caller:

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

    for (int tries = 0; tries < 4; tries++) {
        if (fcntl(fd, F_SETLKW, &fl) == 0)
            return 0;
        if (errno != ENOLCK)
            return -1;
        sleep(1 << tries);
    }
    return -1;
}
```

## Python handling

The fcntl module raises OSError carrying the errno. Check exc.errno against errno.ENOLCK, which Python provides on every platform that defines the symbol. Pair the retry with a log line naming the path, because the lock service is usually on another machine and the path is the only clue to which mount is failing.

## What to inspect first

Before adding retries, check whether the mount actually supports locking and whether the lock service on the server is running. Local lock exhaustion is a different problem: look at how many descriptors the process holds, and whether a long-running program is leaking locks it never releases.

## Two kinds of lock

fcntl() record locks belong to a process and cover a byte range, and closing any descriptor for that file releases the process's locks on it, a POSIX rule that surprises many programs. flock() locks belong to an open file description and cover the whole file. The two families do not interact reliably, so a program that mixes them can deadlock or appear unlocked. The lock table limit that produces this errno applies to the record locks, so a program that splits one file into many small ranges uses the table faster than one that locks the file once.

## Sizing the lock table

The number of record locks a system allows is a shared resource, and it is consumed by every process on the machine. A single program that locks thousands of small ranges can exhaust it for everything else. When a program needs many locks, it is usually better to lock a single file or a lock file that guards a group of records, and to release the lock as soon as the critical section ends. Measuring how many locks a process holds at peak is a practical first step before changing any limits.
