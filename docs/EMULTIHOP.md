# EMULTIHOP: Multihop attempted

EMULTIHOP is a reserved errno value meant to signal that a request would need to cross more than one remote system, and that the local implementation refuses to make the attempt.

The value is 95 on macOS, where the header marks it as reserved, and 72 on Linux, where it is used by a small number of network file system paths.

## What the name promises

The POSIX idea behind the value is a path that passes through a remote system and then through another remote system. An implementation that does not support that chaining returns EMULTIHOP instead of trying a route it cannot protect. The same reasoning applies to any cross-mount operation that depends on a link which is not local.

In practice the error is rare. Most applications never create a request that can reach it, and the ones that do usually run into it on a mount that is itself remote and whose server forwards the request onward.

## Where it appears

On macOS the value exists in the headers so that code compiles, and the kernel does not normally produce it for ordinary file operations. Treat any EMULTIHOP you see on macOS as something to investigate in the file system layer or in a third-party driver, not as normal output from `open` or `stat`.

On Linux, some network file system clients can return it when a server forwards a request to another host that the client cannot reach directly. The trigger is a configuration problem: a mount that points at a server which itself depends on another remote mount. Removing the chain, mounting the second server directly, or fixing the server's routing usually clears the error.

## Checking the value in Python

The Python `errno` module includes `EMULTIHOP` on both systems, so a program can compare against it directly. This short script prints the local number and name for the value, which is useful when you are reading a log written on another machine.

```python
import errno
import os

code = errno.EMULTIHOP
print(code, errno.errorcode.get(code), os.strerror(code))
```

Run it on each machine where the numbers matter. The printed number is the local one, so do not copy a value from a macOS log into a Linux comparison.

## Handling it in a program

Treat EMULTIHOP as a permanent condition for the particular path. Retrying the same path against the same remote chain will return it again. The useful response is to fall back to a direct route, report the mount topology to the operator, or give up with a message that names the path.

Avoid turning EMULTIHOP into a generic network failure. It says something specific about routing, and a message that says "connection error" sends the reader to the wrong layer. If the program has a list of fallback paths, skip the chained ones when the error appears and continue with the next path.

## Mistakes to avoid

Assuming the value is a bug in the program is common and usually wrong. Another error is checking for it with a hard-coded number, which breaks across platforms. The third is interpreting it on macOS as a sign of a network problem when the more likely explanation is an unexpected driver layer. Confirm the topology first, then change the code.

## Documenting the expected topology

A program that depends on a remote mount should state its topology in its own documentation: which server holds the data, and whether that server mounts anything else. A short note in the deployment guide makes the chain visible to the next operator, and it turns a future EMULTIHOP into a check against the note rather than a search through the mount table.
