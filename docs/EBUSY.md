# EBUSY: Device or resource busy (errno 16)

EBUSY signals that the object an operation targets is in use in a way that prevents the requested change, so the kernel refuses until the current user releases it.

## Operations that return it

The most common sources are unmounting and removing things. `umount(2)` returns EBUSY when a file on the filesystem is still open or when a process has its working directory inside the mount point. `rmdir` and `unlink` can return it on some systems when the target is a mount point or is held by the kernel. Removing a kernel module with `rmmod` fails with EBUSY while its reference count is nonzero.

Locking primitives have their own use of the value. A `pthread_mutex_trylock` call returns EBUSY when the mutex is already held, which is a normal result rather than a fault. `sem_trywait` is a similar case but reports EAGAIN instead. Read the manual page of the specific function, because the meaning is not the same everywhere.

On macOS, `umount` reports EBUSY for the same reason as Linux: an open file or a process's current directory on the volume.

## Finding the holder on Linux

Before forcing anything, identify the process holding the resource:

```sh
fuser -vm /mnt/data
lsof +f -- /mnt/data
```

`fuser -vm` lists processes with files open on the filesystem containing that path. `lsof +f -- ` restricts output to the given mount point and shows the command and PID for each open file. Once the holder is known, the usual remedy is to ask it to exit, change its working directory, or close the file descriptor, rather than to kill it unconditionally.

## Writing code that waits or gives up

Retrying a busy resource is reasonable when the holder is expected to release it soon, such as a lock held for a short critical section. It is not reasonable when the holder is a long-lived process, because the loop simply burns time. Bound the wait with a deadline and report the failure with the resource name.

```python
import errno
import subprocess
import time

def unmount_with_retry(path, attempts=5, delay=1.0):
    for _ in range(attempts):
        result = subprocess.run(["umount", path], capture_output=True)
        if result.returncode == 0:
            return True
        if b"busy" not in result.stderr.lower():
            break
        time.sleep(delay)
        delay *= 2
    return False
```

The function matches on the message text because the shell tool does not expose the errno directly. A C or Go program that calls the syscall should compare the numeric value against `EBUSY` instead of parsing strings.

## Design habits that avoid it

Keep mount points separate from working directories used by long-running services, and launch services with their working directory set to a neutral location such as `/`. Close files promptly after use. Load modules and filesystems through the init system so that their lifetimes match the service that depends on them, which makes the order of teardown explicit.

## Reading the errno correctly

EBUSY is a temporary condition in the sense that it clears when the holder lets go. It is different from ETXTBSY, which concerns a program image that is being executed, and from EAGAIN, which means the operation would block and should be tried later without the resource being in any particular state. When the cause is a stale mount or a leaked descriptor, the error recurs until the holder is found.
