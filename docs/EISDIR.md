# EISDIR: Is a directory (errno 21)

EISDIR is returned when an operation that is meaningful only for non-directory files is applied to a directory, such as trying to open a directory for writing or to read its contents as a byte stream.

## Calls that produce it

`open(2)` with write access (`O_WRONLY` or `O_RDWR`, or `O_TRUNC` combined with them) fails with EISDIR when the path names a directory. Opening a directory read-only succeeds, which is how `opendir` works internally, so the error appears only when the program asks for write access by mistake. `read(2)` on a descriptor that refers to a directory returns EISDIR, because a directory's contents are a list of entries, not a byte sequence. `unlink` on a directory returns EISDIR on Linux, where removing a directory needs `rmdir` instead, although some systems return EPERM for the same call. `truncate` and `rename` over a directory produce related errors depending on which side is the directory.

The failure is usually silent in the sense that no data is damaged. The program stops at the first write and reports the errno, so it is a clear signal, but only if the message is surfaced.

On macOS and BSD systems the numeric value and the wording "Is a directory" are the same, and `cat` on a directory reports it in exactly this way.

## Confirming the type

Before writing, check the path:

```sh
stat -c '%F %n' /var/lib/app/output
# directory /var/lib/app/output
```

If the path is a directory where a file was intended, the fix is in the name the program constructs. A common cause is an output argument that ends with a slash or that points at a folder in which the program was meant to create a file.

## Handling it in Go

Go's `os.OpenFile` returns an error that wraps the syscall errno, which can be checked with `errors.Is` against `syscall.EISDIR`. The following function appends a suffix when the name is a directory, instead of failing.

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"path/filepath"
	"syscall"
)

func openOutput(path string) (*os.File, error) {
	f, err := os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, 0644)
	if errors.Is(err, syscall.EISDIR) {
		alt := filepath.Join(path, "output.dat")
		fmt.Printf("%s is a directory; writing to %s\n", path, alt)
		return os.OpenFile(alt, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, 0644)
	}
	return f, err
}
```

Whether to fall back or fail is a policy decision. Silently writing into a directory is rarely what a caller wants, so many programs should return an error rather than the fallback shown here.

## Reading a directory by mistake

Tools that treat their argument as a file, such as a parser that reads from a path, produce EISDIR when a user passes a folder. The fix is to check `os.path.isdir` or `stat` before reading and to print a usage message that names the expected type. The same thing happens in C. `fopen(path, "w")` on a directory returns NULL with errno set to EISDIR, and code that tests only the return value will not say why the open failed. Print `strerror(errno)` immediately after the failing call, before any other library function can overwrite errno. Command-line tools show the identical message: `cat` given a folder prints "Is a directory" and continues with its other arguments.

Some programs prefer to walk the directory and process each regular file instead, which is a deliberate behaviour that should be documented.

## Distinguishing it from ENOTDIR

EISDIR and ENOTDIR are mirror images. EISDIR says the object is a directory when the caller wanted something else. ENOTDIR says a path component is not a directory when the caller needed one. A quick way to keep them straight is to ask which type the call expected at the failing point: a file where a folder belonged gives ENOTDIR, and a folder where a file belonged gives EISDIR.
