# EBADEXEC: the file that was launched is not a runnable program or library

EBADEXEC is the errno value for an attempt to execute or load a file whose contents the loader does not recognise as a valid program or shared library for this system.

## Number and name

On macOS the constant is 85 with the text "Bad executable (or shared library)". On x86-64 Linux the number 85 is ERESTART, an internal code for restarting an interrupted call, and glibc defines no EBADEXEC. Because the number is reused on Linux for something unrelated, reference the symbol through a guard instead of writing 85 in code or in a runbook.

## Where it comes from

The error is raised when the kernel or the dynamic loader reads the header of a file it was asked to run or map, and finds a structure it cannot accept. The launch path goes through execve or posix_spawn, and the dynamic loader raises the same condition for a library that it was asked to load. A failure during that header check is more likely to be a bad file than a permission problem, which is reported separately.

## Typical causes

- A text file without a leading interpreter line, or with the wrong one, was made executable.
- A build artefact was copied while incomplete, so the header or the load commands are truncated.
- A shell script was saved with CRLF line endings, which some interpreters reject.
- A library was installed in place of a program, or the wrong file was renamed to the expected name.

## Inspecting the file

The file command reports the format it detects, and the linker's own tools show what a Mach-O file expects. Running them on the suspect file is usually faster than reading code:

```sh
#!/bin/sh
f="$1"
file "$f"
otool -hv "$f" 2>/dev/null | head -n 5
otool -L "$f" 2>/dev/null
```

If file reports plain text where a binary was expected, the build copied the wrong output. If otool prints nothing, the content is not a Mach-O image at all.

## Handling it in C

When the program launches a child, check the result of execve() in the child, and when errno equals EBADEXEC report the path being executed. Guard the comparison with #ifdef EBADEXEC. Because execve() only returns on failure, the code after the call is the error path, so it should exit without flushing shared buffers.

## Handling it in Python

Use subprocess and catch OSError. Read the errno attribute and compare it with getattr(errno, "EBADEXEC", None). Name the executable and its arguments in the message. Do not fall back to running the file through a shell, because that can hide the real fault and run a file that was never meant to be executed.

## Prevention

Build artefacts should be checked before they are published. A quick test that runs the file's own version command, or that inspects its header, catches most truncated copies before a user sees an unhelpful error.

## Interpreter lines and missing interpreters

When a script begins with a line that starts with a hash and an exclamation mark, the kernel runs the program named on that line and passes the script as an argument. A missing interpreter does not produce this error. It produces a no-such-file error for the interpreter path, which can be confusing because the script file exists. EBADEXEC points at the file's own contents, so the first check is whether the first line is what was intended, and the second is whether the named interpreter exists at that path.

## Checking execute permission separately

This error concerns the file's contents rather than its mode bits, so a file can be executable and still produce it. A missing execute bit normally produces a permission error instead. Checking the mode with ls -l and the contents with file answers both questions, and keeping the two checks separate stops a developer from changing permissions to fix a problem that lies in the build output.
