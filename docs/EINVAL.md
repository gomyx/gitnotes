# EINVAL: Invalid argument (errno 22)

EINVAL is the general-purpose rejection: a system call received an argument whose value, combination, or alignment the kernel does not accept, and no more specific errno describes the problem.

## Why it is so broad

Unlike EACCES or ENOENT, EINVAL does not name a condition in the world. It names a defect in the request. Many calls use it for several unrelated checks, so the errno alone rarely identifies the bad argument. A single `mmap` call, for example, can return EINVAL because the address is not page aligned, because the length is zero, because the flags combine incompatible modes, or because the file offset is negative. The same is true of `fcntl`, `ioctl`, `setsockopt`, `lseek`, and many others.

The error is also returned when an operation is applied to the wrong kind of object in some interfaces. `lseek` on a pipe is an exception that gets its own errno (ESPIPE), but some `ioctl` and `setsockopt` requests return EINVAL for an unsupported option on a particular socket type. Read the manual page of the exact call; the list of EINVAL conditions is specific to each interface.

On macOS the same numeric value and message appear, and the set of conditions that produce it differs slightly across calls. Check the flag and argument rules of the BSD variant separately if the code must run there.

## Checking the arguments systematically

Start by listing what the call requires. For `mmap`, the address must be page aligned if `MAP_FIXED` is used, the length must be positive, and the flags must include exactly one of `MAP_SHARED` or `MAP_PRIVATE`. For `lseek`, the whence value must be one of the three constants. Writing those requirements down, then testing each one at the call site, is quicker than guessing.

```c
#include <errno.h>
#include <stddef.h>
#include <stdio.h>
#include <string.h>
#include <sys/mman.h>
#include <unistd.h>

void *map_region(size_t len, int fd, off_t offset)
{
    if (len == 0) {
        errno = EINVAL;
        return MAP_FAILED;
    }
    long page = sysconf(_SC_PAGESIZE);
    if (offset % page != 0) {
        fprintf(stderr, "offset %lld is not a multiple of page size %ld\n",
                (long long)offset, page);
        errno = EINVAL;
        return MAP_FAILED;
    }
    void *p = mmap(NULL, len, PROT_READ, MAP_PRIVATE, fd, offset);
    if (p == MAP_FAILED)
        fprintf(stderr, "mmap: %s\n", strerror(errno));
    return p;
}
```

The explicit alignment check reports the real defect, which the errno does not.

## Common triggers outside C

Shell tools surface EINVAL in less obvious ways. `dd` with a block size that is not a multiple of the device's sector size can fail on a raw device. `truncate` with a negative length is rejected. Filesystem utilities pass EINVAL through when a superblock field has an impossible value, which is a sign of corruption rather than a bad command.

## Handling it in Python

Python wraps the call in `OSError`, and the errno is available as `exc.errno`. A helper that adjusts a request size before retrying with a smaller value is a reasonable use of the error, but only when the rejection is known to be about size.

```python
import errno
import mmap

def map_file(fh, size):
    try:
        return mmap.mmap(fh.fileno(), size, access=mmap.ACCESS_READ)
    except OSError as exc:
        if exc.errno == errno.EINVAL and size > 0:
            raise ValueError(
                f"mmap rejected size={size}; empty files cannot be mapped"
            ) from exc
        raise
```

Python's own checks raise `ValueError` for many bad arguments before the kernel is involved, so an EINVAL reaching this level usually reflects a condition that only the kernel can see.

## Reducing the frequency

Validate inputs at the boundary where they are accepted, not at the point of the system call. A configuration value that will be used as a block size should be checked when it is read. Test edge cases explicitly: zero, one, the maximum allowed value, and values that are not multiples of the required alignment. Most EINVAL reports come from exactly these inputs.

## Reading the message

The text "Invalid argument" carries no information, so the diagnosis depends on the call. Look at the manual page for the specific function, list its documented EINVAL conditions, and compare each against the actual values. Tracing the call with `strace` shows the arguments as passed, which removes guesswork about what the program really sent.
