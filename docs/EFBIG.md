# EFBIG: File too large (errno 27)

EFBIG is returned when a write or a truncate would make a file exceed the largest size the filesystem or the process is configured to allow.

## Limits that produce it

Several ceilings can apply, and EFBIG does not say which one was reached. The filesystem has a maximum file size set by its on-disk format; a classic 32-bit filesystem layout tops out at a few gigabytes, while larger formats allow far more. The process has an optional file size limit, set with `setrlimit(RLIMIT_FSIZE)` or `ulimit -f`, and writing past it makes the kernel deliver SIGXFSZ to the process as well as returning EFBIG. Unless the program ignores or catches that signal, the default action terminates it, so an EFBIG from a long-running job may arrive as a sudden death with a core-dump-like message rather than as an error return.

A 32-bit program that opens a large file without large-file support can also hit the limit at 2 GiB, because the offset type is too narrow. On Linux the fix is to compile with `_FILE_OFFSET_BITS=64`, which makes `off_t` 64 bits. Most modern toolchains set this by default for new projects, but older build systems do not.

On macOS the same errno applies, and the file size limit depends on the filesystem in use. Check the filesystem type rather than assuming a particular number.

## Checking the limits

The per-process limit is visible from the shell:

```sh
ulimit -f
```

A value of `unlimited` means the process is not constrained by RLIMIT_FSIZE. The number is given in the shell's block units, which differ between shells, so read that shell's manual before converting it to bytes. The filesystem ceiling is not shown by any single command, but the filesystem type is:

```sh
df -T /var/data
```

Look up that type's documented maximum file size before depending on a number.

## Handling it in C

Programs that write large output should check the return value of every `write` and handle a short count. EFBIG is reported on the call that would cross the limit, and any data before that point has been written. The following loop reports the problem and stops cleanly.

```c
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int write_all(int fd, const char *buf, size_t len)
{
    while (len > 0) {
        ssize_t n = write(fd, buf, len);
        if (n < 0) {
            if (errno == EINTR)
                continue;
            fprintf(stderr, "write: %s (file may be truncated)\n",
                    strerror(errno));
            return -1;
        }
        buf += n;
        len -= (size_t)n;
    }
    return 0;
}
```

The message says the file may be truncated, which is the honest state after a failed write. The caller should not assume the output is complete.

## Splitting output

When the file cannot grow, the practical fix is to split the output into several files and record the sequence. Rotate on a size threshold well below the limit, so the rotation happens before the error. Naming the parts with a zero-padded index keeps them ordered when listed. Tools that consume the output must then read the parts in order, which is a constraint worth documenting in the same place as the format.

## Logs and archives

Log writers are the most common victims. A daemon that writes one ever-growing log file hits the process limit set by its supervisor, and the signal then kills it during a busy period. Configure the supervisor to set RLIMIT_FSIZE to unlimited for the daemon, or switch to a rotating logger that never reaches the ceiling. Archive tools that write a single large tarball can hit the filesystem format limit; splitting the archive is the usual remedy.

## Keeping it apart from ENOSPC

EFBIG concerns the size of one file. ENOSPC means the filesystem has no free blocks left for any file. A full disk can produce ENOSPC on a small write to a small file, and a huge file can produce EFBIG even when the disk has plenty of room. Checking free space with `df` and the file size against the limit tells the two cases apart.
