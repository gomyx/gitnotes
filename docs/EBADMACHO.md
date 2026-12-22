# EBADMACHO: a Mach-O file is structurally damaged or incomplete

EBADMACHO is the errno value raised when the loader or a parsing library finds that a Mach-O file's headers, load commands, or segment table do not add up, so the file cannot be mapped.

## Value and name

macOS defines EBADMACHO as 88 with the text "Malformed Mach-O file". On x86-64 Linux the number 88 is ENOTSOCK, which means an operation was attempted on something that is not a socket. glibc provides no EBADMACHO symbol, and a Linux build that reads a Mach-O file would see a generic parse failure from its own library instead.

## What makes a file malformed

A Mach-O file begins with a header that states how many load commands follow and how large they are. Each command describes a segment or a dependency, and the offsets inside them must point inside the file. When the file is shorter than its headers claim, or when an offset points beyond the end, the parser stops and reports the problem. Partial downloads, interrupted copies, and files that were stripped or patched by hand are the common causes.

## Checking with a Go parser

Go's standard library includes a Mach-O reader in the debug package. Opening a file and checking the error is a fast way to tell whether the structure is intact, without running the program:

```go
package main

import (
	"debug/macho"
	"fmt"
	"os"
)

func main() {
	f, err := macho.Open(os.Args[1])
	if err != nil {
		fmt.Fprintln(os.Stderr, "malformed or not Mach-O:", err)
		os.Exit(1)
	}
	defer f.Close()
	fmt.Println("load commands:", len(f.Loads))
}
```

A file that parses cleanly here is unlikely to be the cause of the loader error, which points the search toward signing or dependencies instead. The Go reader is an analysis aid and does not reproduce the kernel's checks exactly.

## Triage steps

Compare the file size with the size the build reported. A short file usually means an interrupted transfer, so copy it again and verify with a checksum. If the size matches, look at how the file was produced. Post-processing tools that rewrite headers can leave the offsets out of step with the data.

## Handling it in C and Python

In C, a loader-style program that maps a file with mmap() should check the header magic and the load command count before trusting any offset. The errno check uses #ifdef EBADMACHO. In Python, a call that parses a Mach-O file through a library can raise its own exception, so catch that type and also check OSError.errno against getattr(errno, "EBADMACHO", None) for the cases where the value comes through the system.

## Preventing it

Verify artefacts after transfer and before they are published. A checksum comparison is cheap, and it catches the truncated copies that produce most of these reports.

## Magic numbers and load commands

A 64-bit Mach-O file on a little-endian machine begins with the magic word 0xfeedfacf, and the header that follows records the number of load commands and their total size. Each command begins with a type and a size, and the parser walks them in order. A size that is zero, or one that overruns the header block, is a clear sign of damage. Checking the magic word and the command count before reading anything else rejects most truncated files in a few microseconds.

## Comparing against a known-good build

When a file fails to load and the structure is unclear, a second build from the same source is a useful reference. Compare the load command counts and the segment sizes of both files. A difference in only one segment points at the stage that produced the bad file, while differences everywhere suggest a transfer problem that touched the whole file.
