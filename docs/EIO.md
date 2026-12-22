# EIO: Input/output error

EIO is errno value 5, a general report that the lower layers of storage or a device failed to complete a transfer, and it tells the caller that the data may be incomplete or unavailable.

## Where it originates

The error is raised by a driver, a filesystem, or a network filesystem client when the underlying hardware or protocol reports a failure it cannot recover from internally. A failing disk, a damaged directory structure, and a dropped connection to a remote mount can all surface as this value. Because the error describes the storage layer rather than the program's request, the same call may succeed later or may keep failing until the underlying problem is repaired. The strerror text is "Input/output error" on Linux and on BSD-derived systems alike.

## Checking what failed

Since EIO hides the specific cause, a program should record which file and which operation produced it, and it should not try to guess from the number alone. Comparing the failing path against the set of mounts and devices in use often narrows things down. A check of free space or a verification pass over the filesystem belongs to the operator's toolkit, not to the program, but the program can record enough detail to make that investigation quick.

## Handling it in Go

Go surfaces errno values inside a wrapped error, so the test should use errors.Is with the syscall constant. The example reads a file and reports the condition in plain words, leaving the wrapped error available for logging.

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"syscall"
)

func main() {
	_, err := os.ReadFile("/path/to/file")
	if errors.Is(err, syscall.EIO) {
		fmt.Println("the storage layer reported an I/O error")
	}
}
```

Comparing the error directly with the constant would miss the wrapping, so the errors.Is form is the reliable one.

## Retrying safely

An EIO failure may be transient on a network filesystem, but it may equally indicate lost data on a local disk. Retrying a read a small number of times with a pause is reasonable for remote mounts. For writes, retrying is risky, because a partial write may already have reached part of the file, and a retry could duplicate content. Writing to a temporary file and renaming it into place after a successful flush avoids that hazard.

## Recovery and reporting

When the error persists, the program should stop and surface the failure rather than continue with stale or empty data. The message should name the file, the operation, and the time, so that someone reading the system log can match it against hardware or network events. Silently skipping the file hides a problem that will grow worse as the device degrades.

Metrics help as well. Counting EIO results per file system and per device over time reveals a pattern that a single failure would hide. A slow rise in the count often precedes a full failure, which gives operators time to move data before it becomes unreadable. Exporting these counters next to other health measurements makes the trend visible alongside latency and free space.

Backups deserve a specific check after this error. Verifying each copied file against a checksum taken from the source catches silent damage that a successful copy call would otherwise hide, and it is the only dependable evidence that the data survived intact.

Recording the last successful transfer for each device gives a useful baseline. When an error arrives, the time since that transfer shows whether the device has been failing for a while or broke suddenly, and that distinction guides how urgently the operator should respond.
