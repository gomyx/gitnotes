# ENOMEM: Cannot allocate memory (errno 12)

ENOMEM is the error a kernel reports when it cannot satisfy a request for memory, whether that request asks for a new anonymous mapping, extra page tables, or an internal kernel object such as a socket buffer.

## Which calls report it

On Linux, `mmap(2)`, `brk(2)`, `mremap(2)`, `fork(2)` and `clone(2)` can all fail with ENOMEM. The C library's `malloc` does not make a system call of its own that you would inspect; when it returns NULL it has set errno to ENOMEM, and the value usually comes from an `mmap` or `brk` call that it made internally. File and socket calls can also return ENOMEM when the kernel cannot allocate an inode, a dentry, or a buffer on the caller's behalf. Treat the errno value as "the kernel ran out of something it needed to allocate", not as a statement about the file or socket you named.

On macOS and other BSD-derived systems, the same numeric value comes back mostly from memory-mapping calls when the process cannot reserve address space. The message text is the same.

## Typical causes

- Address-space exhaustion in a 32-bit process, which can fail long before the machine runs out of RAM.
- A resource limit set with `setrlimit(RLIMIT_AS)` or `ulimit -v`. The process hits its own ceiling, not the system's.
- Overcommit policy. On Linux with `vm.overcommit_memory=2`, the kernel refuses commits once the commit limit is reached, even when pages are still free.
- A cgroup memory limit. The allocation fails inside the group while the host still has memory to spare.
- A genuine leak, or a request whose size was computed from untrusted input, such as a length field read from a file that claims several gigabytes.

## Handling it in C

Check every allocation. `realloc` is the case people get wrong: on failure it returns NULL and leaves the original block alive, so assigning its result straight back to the pointer leaks memory.

```c
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int grow_buffer(char **buf, size_t want)
{
    char *p = realloc(*buf, want);
    if (p == NULL) {
        fprintf(stderr, "realloc(%zu) failed: %s\n",
                want, strerror(ENOMEM));
        return -1;   /* *buf is unchanged and still owned by the caller */
    }
    *buf = p;
    return 0;
}
```

Return the error up the call chain instead of calling `abort()` inside a library. Only the application knows whether the job can be retried with less work.

## Recovery strategies

Reducing the size of the request is usually more effective than retrying the same one. Stream a large file in fixed-size chunks rather than reading it whole, cap caches with an explicit byte budget, and free intermediate structures before building the next one. A retry loop that asks for the same allocation again and again tends to spin without giving the system any time to reclaim memory, so add a backoff or fail the operation.

Log the requested size together with the failing call. A bare "out of memory" line tells the next reader nothing about whether the request was 4 KB or 4 GB.

## Diagnosing from outside

On Linux, `/proc/<pid>/status` reports `VmSize` and `VmRSS`, which separate reserved address space from resident pages. Compare `VmSize` with `ulimit -v` to see whether an address-space ceiling is responsible. For cgroup v2, read `memory.max` and `memory.events` in the group's directory; a growing `oom` or `max` counter confirms that the group, not the host, ran out. The kernel log (`dmesg`) records OOM-killer activity, which is a different outcome from ENOMEM: a process that is killed never sees the error at all.
