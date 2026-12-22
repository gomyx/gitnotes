# EMFILE: Too many open files (errno 24)

EMFILE is returned when a process tries to open another file descriptor but already holds as many as its per-process limit allows.

## The limit involved

Each process has a soft and a hard limit on descriptors, set with `setrlimit(RLIMIT_NOFILE)` and shown by `ulimit -n` in most shells. The soft limit is the one enforced on each call; a process may raise it up to the hard limit without special privileges. Calls that allocate a descriptor, including `open`, `socket`, `accept`, `pipe`, `dup`, `epoll_create`, and `eventfd`, return EMFILE when the count of descriptors already held equals the soft limit. The number counts every descriptor, including standard input, output, and error, and sockets and pipes count as much as regular files.

The corresponding system-wide table is a different resource. When it is full, the error is ENFILE instead. Both can occur on the same host, and a process that sees EMFILE with a low descriptor count is unlikely to be the problem.

On macOS the same errno and the same `RLIMIT_NOFILE` resource apply, and the default soft limit is often much lower than on Linux servers, which makes the error common on developer machines running large builds.

## Measuring and raising the limit

Check the limit and the current count before changing anything:

```sh
ulimit -n
ls /proc/$$/fd | wc -l
```

The second command works on Linux and counts the descriptors held by the shell itself. For a running service, read `/proc/<pid>/limits` for the configured soft and hard values and count `/proc/<pid>/fd` entries.

Raising the limit for the shell with `ulimit -n 4096` helps only within that shell and its children. A service started by a supervisor needs the limit set in the unit file or the supervisor's configuration. Lowering the limit to match a test is also a common way to reproduce the error on purpose.

## Handling it in Go

Go's runtime raises the soft limit to the hard limit at startup on many systems, but code that depends on a specific value should check it. The following function reports the remaining headroom and returns a clear error instead of failing inside a later `Open`.

```go
package main

import (
	"fmt"
	"syscall"
)

func descriptorHeadroom() (int, error) {
	var rl syscall.Rlimit
	if err := syscall.Getrlimit(syscall.RLIMIT_NOFILE, &rl); err != nil {
		return 0, err
	}
	return int(rl.Cur), nil
}

func main() {
	n, err := descriptorHeadroom()
	if err != nil {
		fmt.Println("getrlimit:", err)
		return
	}
	fmt.Printf("soft limit on open descriptors: %d\n", n)
}
```

The soft limit is a ceiling for the whole process, not a per-goroutine allowance, so concurrency settings should be derived from it rather than fixed.

## Finding the leak

Raising the limit hides a leak without curing it. A descriptor that is opened and never closed usually comes from one of a few places: an HTTP response body that is not drained and closed, a file opened inside a loop without a matching close, or a goroutine that blocks forever while holding a connection. Taking the count twice, a minute apart, under steady load shows whether the number grows without bound. The paths in `/proc/<pid>/fd` point to the files and sockets involved, which narrows the search to a specific call site.

## Prevention

Close descriptors on every path, including error paths, using `defer` in Go, `with` in Python, or a single cleanup label in C. Pool long-lived connections instead of opening one per request. Set `FD_CLOEXEC` on descriptors that must not pass into child processes, so that a fork does not carry them along and make the count look larger than the program's own use.

## Related errors

ENFILE concerns the system table, and EACCES and ENOENT concern access and naming. EMFILE is the one to expect when a service handles many clients or files at once and its limit was never raised from the default.
