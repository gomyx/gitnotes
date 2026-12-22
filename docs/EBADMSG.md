# EBADMSG: Bad message

EBADMSG reports that data arrived in a shape the reader cannot interpret, most often because the next item in a stream is not the kind of message the caller asked for.

The number is 94 on macOS and 74 on Linux. The name is what matters in code, so write the comparison against `EBADMSG` and let the header supply the value.

## Where it originates

POSIX ties EBADMSG to the STREAMS interface. A `read(2)` on a STREAMS file descriptor returns it when the message at the head of the queue is not a data message, for example a control message where the caller expected bytes. Programs that never use STREAMS will rarely see it from that path.

The second source is data corruption. Linux reuses the value for a few cases in kernel subsystems where stored or transmitted data fails a structural check, and a filesystem or a device driver may surface that failure to user space. The exact conditions differ between kernel versions and between file systems, so when a specific call returns EBADMSG, the documentation for that call is the authority, not this summary.

macOS defines the value and the STREAMS-related meaning, but it does not implement STREAMS in the way System V did, so on macOS the error is almost always a sign of a corrupted input or a bug in a library that expects a message framing that is absent.

## What it looks like to a caller

The error arrives like any other failed system call. A return of -1 with errno set to EBADMSG means the call did not complete, and any bytes already copied into the caller's buffer should be treated as undefined. Do not parse a partly filled buffer. Discard the read, record the error with the file or socket it came from, and decide whether the stream can continue.

Because the cause is usually the data rather than the program's state, retrying the same read normally returns the same error. A retry is worth one attempt only when the source is a device that can resend, such as a serial link whose framing may have slipped.

## Handling it in Go

Go exposes the constant through the `syscall` package on both systems. Use `errors.Is` so the check works when the error has been wrapped by `os` or `io` helpers.

```go
package frame

import (
	"errors"
	"fmt"
	"io"
	"syscall"
)

// readRecord wraps a read and marks framing errors for the caller.
func readRecord(r io.Reader, buf []byte) (int, error) {
	n, err := r.Read(buf)
	if errors.Is(err, syscall.EBADMSG) {
		return 0, fmt.Errorf("record framing damaged: %w", err)
	}
	return n, err
}
```

Wrapping with `%w` keeps the original errno available to upstream code that wants to inspect it, while the message tells an operator where to look.

## Practical checks

Log the file descriptor type and the number of bytes read before the failure. If the read came from a socket or pipe, compare the sender's framing with the receiver's. A mismatched length prefix or a missing delimiter produces the same symptom as corruption, and it is cheaper to rule out than a disk fault.

When the data source is a file, run the platform's file-system check before blaming the program, and compare a checksum of the file with a known-good copy if one exists.

## Summary of mistakes

Parsing the buffer after EBADMSG, retrying without a fresh source, and treating the value as an out-of-memory condition are the three errors seen most often. Keep the reaction narrow: stop the read, report the framing problem, and move on.
