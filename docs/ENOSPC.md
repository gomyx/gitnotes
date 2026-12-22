# ENOSPC: No space left on device (errno 28)

ENOSPC is returned when a write, create, or allocation needs a new block or directory entry and the filesystem has none available for it.

## What the kernel is out of

Filesystems track two scarce things: data blocks and metadata slots such as inodes. Either can run out, and both produce the same errno. A disk can show plenty of free bytes and still refuse new files because every inode is in use. That happens on filesystems that size their inode table at creation time, and it is common where a directory has accumulated millions of tiny files, such as session caches or mail spools.

Directory growth can also fail. Adding an entry to a directory that needs another block returns ENOSPC when no block is free, even if the new file would fit in an existing one. Some filesystems reserve a portion of their blocks for privileged use, so an unprivileged process can see ENOSPC while the root account can still write. The reservation is set when the filesystem is made and can be inspected with the tools for that filesystem type.

Calls that allocate space include `write`, `fallocate`, `posix_fallocate`, `creat`, `open` with `O_CREAT`, `mkdir`, `symlink`, and `link`. Writing into a file that already has room in its last block usually succeeds, so a failure may appear only after the program has written for a while.

## Checking both resources

Look at blocks and inodes separately:

```sh
df -h /var/lib/app
df -i /var/lib/app
```

The first command reports byte usage, and the second reports inode usage. A filesystem at 100 percent of inodes with free bytes remaining is a common surprise. Deleting the files that accumulated is the usual remedy, and the filesystem may need to be recreated with more inodes if the workload is structural.

To find the directories responsible for the bytes, a size summary helps:

```sh
du -x -h --max-depth=2 /var/lib/app | sort -h | tail
```

The `-x` flag keeps `du` on one filesystem, so mounted volumes do not distort the count.

## Handling it in Python

Python raises `OSError` with `errno` set to `errno.ENOSPC`. A writer that owns its output can release space it allocated earlier, such as a temporary file, before failing. The sketch below writes to a temporary file and removes it on failure so that a half-written result never sits in the directory.

```python
import errno
import os
import tempfile

def write_atomic(path, data):
    directory = os.path.dirname(path) or "."
    fd, tmp = tempfile.mkstemp(dir=directory, suffix=".part")
    try:
        with os.fdopen(fd, "wb") as fh:
            fh.write(data)
            fh.flush()
            os.fsync(fh.fileno())
        os.replace(tmp, path)
    except OSError as exc:
        os.unlink(tmp)
        if exc.errno == errno.ENOSPC:
            raise RuntimeError(f"no space left writing {path}") from exc
        raise
```

The temporary file is removed before the exception propagates, so a full disk does not leave a stub behind to confuse the next run.

## Preventing it

Set a retention policy on anything that grows: rotate logs, expire caches, and delete intermediate build outputs. Monitor both byte and inode usage, and alert before either reaches its ceiling rather than after writes start to fail. Keep write-heavy work on its own filesystem where possible, so a runaway job cannot starve the system partition.

## Reading the cause after the fact

Once a service has failed with ENOSPC, the logs may not show it, because the logger itself may be unable to write. Check the filesystem state first, then look for the largest or fastest-growing directories. A deleted file that a process still holds open keeps its blocks until the process closes it, and `lsof` on the mount point reveals such files, which explains a disk that stays full after a cleanup.

## Distinguishing it from EFBIG and EDQUOT

ENOSPC is about the filesystem running out of room. EFBIG is about one file exceeding its size ceiling. Disk quotas produce a separate error, EDQUOT, which reports that the user or group has used its allotment even though the filesystem still has space. Checking which one appears is the first step, because the fixes differ: free space, shrink the file, or change the quota.
