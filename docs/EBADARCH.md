# EBADARCH: the executable targets a CPU type this machine cannot run

EBADARCH is the errno value meaning a Mach-O executable or library was built for a processor architecture that the running system cannot execute, such as an x86-64 program on an ARM-based Mac without translation.

## Number and name

macOS defines EBADARCH as 86 with the text "Bad CPU type in executable". On x86-64 Linux the number 86 is ESTRPIPE, a streams error that no longer applies to modern kernels, and glibc has no EBADARCH symbol. Linux handles mismatched architectures differently, usually through an exec format error, so the name belongs to the macOS side of any comparison.

## When it appears

The loader reads the CPU type recorded in the file's header and compares it with the processor it is running on. If the file contains only one architecture and it does not match, the launch fails with this errno. A universal binary carries slices for several architectures, and the loader picks the one that matches. The error therefore means no matching slice exists, rather than that the file is broken.

## Common situations

- A program distributed only as an x86-64 build run on a machine with an ARM processor, where translation is not installed.
- A plug-in or helper library built for the wrong architecture and loaded by a host program.
- A build pipeline that produced a single-architecture binary when a universal one was expected.

## Checking the slices from the shell

The lipo tool lists the architectures stored in a file. Compare that list with the processor the machine reports:

```sh
#!/bin/sh
bin="$1"
echo "file has: $(lipo -archs "$bin" 2>/dev/null)"
echo "machine:  $(uname -m)"
```

A line that lists only the other architecture confirms the mismatch. On Linux the same files are inspected with readelf -h, which shows the machine field.

## Handling it in Python

Python can compare platform.machine() against the architectures found by lipo before launching a helper, which prevents a confusing failure. If the launch still raises OSError, compare the errno attribute with getattr(errno, "EBADARCH", None). Report both the file's architectures and the machine's type in the error text.

## Handling it in C

A C launcher checks execve() and, on a match with EBADARCH, prints the path and the machine type from uname(). The check is wrapped in #ifdef EBADARCH so the same source still compiles on Linux, where the branch is simply never taken.

## Advice

Prefer a universal build when distributing tools to mixed machines. If translation is the intended route, install it explicitly and confirm that the program runs under it, because some programs do not work correctly when translated.

## Building a universal file

When a tool needs to run on both processor types, build each slice separately and combine them with lipo. The create form takes two or more single-architecture files and writes one output that contains each slice. The loader then selects the slice that matches the machine. Keeping the slices in one file avoids shipping two paths for the same tool, and lipo -info prints the architectures in a file for a quick check after a build.

## Checking before launch

A launcher that knows the architectures of the file it is about to start can reject the mismatch before the kernel does, which yields a clearer message. Read the list of slices, compare it with the machine type, and report both lists if nothing matches. The check costs a single process invocation, which is cheap compared with a confusing failure reported to a user who only wanted the tool to start.
