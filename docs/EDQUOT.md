# EDQUOT: disk quota exceeded (errno 69)

EDQUOT is returned when a write or a file creation would take the user or group past its disk quota, even though the file system itself may still have free space.

## Values

BSD-family numbering uses 69, with the message "Disc quota exceeded". Linux uses 122 for the same symbolic name, and its message reads "Disk quota exceeded". The BSD spelling "Disc" is what appears in logs from that family, so match on the symbolic name rather than the text.

## Where it arises

open with O_CREAT, mkdir, and write can all report it, and so can writes that extend an existing file. Quota is charged per user or per group, so a full disk is not required: a small quota on a shared volume is enough to trigger the error while the rest of the disk stays empty. A failure partway through a write may leave a truncated file behind, so check the byte count returned by write rather than assuming that a call which returned without error wrote everything.

## Why it differs from ENOSPC

ENOSPC means the file system has no free blocks at all. EDQUOT means your account has used its allowance, even though blocks may remain. Freeing space elsewhere on the disk does not help a quota failure, because the limit applies to your account. Deleting your own files, or asking an administrator to raise the quota, does help. A program that treats the two errors as the same will tell the user to clean up the wrong thing.

## Writing safely in C

The helper below writes a buffer in a loop, handles short writes and interruptions, and returns the failure without retrying, since a retry cannot succeed until the quota changes.

```c
#include <errno.h>
#include <unistd.h>

/* Writes all of buf. Returns 0 on success, -1 on error; errno is EDQUOT when the quota is full. */
int write_all(int fd, const char *buf, size_t len)
{
    while (len > 0) {
        ssize_t n = write(fd, buf, len);
        if (n < 0) {
            if (errno == EINTR)
                continue;
            return -1;
        }
        buf += n;
        len -= (size_t)n;
    }
    return 0;
}
```

## Recovery

Write to a temporary file and rename it into place only after the data is complete. A quota failure then leaves the old version intact instead of a half-written new one. Report the failure with the quota figures, since the person who must act is usually the account holder or an administrator and not the program. Automated retries should stop at once and raise an alert, because repeating the write only repeats the failure.

## Checking usage before a large job

Before a batch job starts, check how much of the quota remains and compare it with the expected output size. The check is advisory, because another process can use the same quota in the meantime, but it catches the common case where a job is obviously too large. Failing early with a clear message is far better than a run that dies at ninety percent.


A write that fails with this error after writing part of a buffer leaves those bytes on disk, and they count toward the quota. Cleaning up after the failure means deleting the partial file or truncating it to the last complete record, because otherwise the next run starts from a larger usage figure and fails sooner. Tools that report quota usage usually count blocks rather than bytes, so the number they show can run a little ahead of the file sizes a program reports.


On a shared volume, a group quota can run out even when each member's own use looks small. Several people writing to one project directory will exhaust the group's allowance together, and the error appears for whoever writes last. A job that reports this error should name the group in its message, since the account that hit the limit is not always the one that filled it.
