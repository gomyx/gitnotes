# ENFILE: Too many open files in system (errno 23)

ENFILE means the kernel's system-wide table of open file descriptions is full, so no process on the machine can open another file until some descriptions are closed.

## Where the table lives

Every successful `open`, `socket`, `pipe`, `accept`, `epoll_create`, or `memfd_create` allocates an entry in the kernel's global file table. That table has a fixed maximum, and the number is set at boot from available memory. On Linux the ceiling is visible in `/proc/sys/fs/file-max`, and the current usage appears in `/proc/sys/fs/file-nr` as three numbers: allocated, unused but allocated, and the maximum. A process limit (EMFILE) and a system limit can both be hit, but they are separate checks, and ENFILE is the system-wide one.

ENFILE is returned by the same family of calls that return EMFILE. Because the failure is global, it often appears in a program that has few descriptors of its own: the cause may be another process, a leaking daemon, or a burst of short-lived connections on a busy host.

On macOS the errno exists with the same number and meaning, and the system-wide ceiling is set by kernel configuration rather than a proc file.

## Reading the counters

```sh
cat /proc/sys/fs/file-nr
cat /proc/sys/fs/file-max
```

If the first value is close to the third, the table is nearly exhausted. To find the processes responsible, sum the descriptors per process:

```sh
for p in /proc/[0-9]*; do
  n=$(ls "$p/fd" 2>/dev/null | wc -l)
  echo "$n $(cat "$p/comm" 2>/dev/null)"
done | sort -rn | head
```

Run this as root for a complete picture, because processes owned by other users are invisible otherwise. The top of the list is the place to start.

## Handling it in C

Like EMFILE, the error is usually transient only if the holders close their descriptors. A server should refuse new work when it sees ENFILE rather than spin on `accept`, because a tight loop of failing accepts consumes CPU without making progress. Many servers keep a spare descriptor open so they can accept a connection, send an error, and close it when the table is full.

```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

static int spare_fd = -1;

int accept_or_shed(int listen_fd)
{
    int c = accept(listen_fd, NULL, NULL);
    if (c >= 0)
        return c;
    if (errno == ENFILE || errno == EMFILE) {
        close(spare_fd);                 /* free one slot */
        c = accept(listen_fd, NULL, NULL);
        if (c >= 0)
            close(c);                    /* refuse politely */
        spare_fd = open("/dev/null", O_RDONLY);
        fprintf(stderr, "descriptor table full: %s\n", strerror(errno));
    }
    return -1;
}
```

The spare descriptor must be opened once at startup, which the sketch omits for brevity. The pattern is the one used by several long-running network daemons to shed load gracefully.

## Causes worth checking first

A few usual suspects account for most reports. Connection pools that never return sockets to the pool leak slowly until the table fills. Log rotation that renames a file but leaves the old one open keeps disk space and descriptors alive together. Child processes that inherit descriptors they do not need keep them open after the parent closes its copy. The `O_CLOEXEC` flag and the `SOCK_CLOEXEC` option prevent the last case when they are set at creation.

## Raising the limit

Raising `fs.file-max` is sometimes right, but it is a symptom fix unless the usage has been measured and shown to be legitimate. Change it with `sysctl -w fs.file-max=<n>` for the running system and in `/etc/sysctl.d/` for persistence. Per-process limits set by `ulimit -n` do not affect ENFILE at all, since that check is global.

## Distinguishing it from EMFILE

When `ulimit -n` is the bottleneck, the process reports EMFILE. When the whole machine is out of table entries, every process reports ENFILE, including ones that are well within their own limits. A process that sees ENFILE while its own count is low is a victim of someone else's usage, and the proc listing above is the way to find the cause.
