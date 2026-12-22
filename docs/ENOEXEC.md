# ENOEXEC: Exec format error

ENOEXEC is errno value 8, reported when the kernel is asked to execute a file it cannot interpret as a runnable program, either because the contents are not in a recognized format or because the header is malformed.

## What the kernel rejected

When execve receives a path, the kernel inspects the first bytes of the file to decide how to run it. A native executable has a recognized header for the system's architecture, and a script begins with a line that names an interpreter. If neither pattern matches, the call fails with this value. The rejection happens before any code in the file runs, so nothing the file contains has been executed when the error appears.

## Common causes

A binary built for a different processor architecture is one frequent source, since the header describes a format the current machine does not accept. A text file with execute permission but no interpreter line produces the same result when it is run directly. A script saved with Windows line endings can fail in a similar way, because the interpreter name it names ends in a stray carriage return. Truncated downloads and half-written build outputs also yield a file whose header is invalid.

## Shebang lines

For scripts, the first line must begin with a number sign and an exclamation mark, followed by the interpreter path and any arguments. The path must be absolute, and it must point to an existing program. A missing interpreter usually produces a different error, so when this value appears for a script, the first thing to check is whether the first line is exactly what the kernel expects. Viewing it with a tool that shows hidden characters often reveals the problem at once.

## Checking an executable from C

A launcher can try execv directly and interpret the failure. The function returns only when it fails, which makes the following code straightforward. Reporting the name and the reason gives the operator something to act on.

```c
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int run_program(char *const argv[]) {
    execv(argv[0], argv);
    if (errno == ENOEXEC) {
        fprintf(stderr, "%s: not in a recognized executable format\n", argv[0]);
    } else {
        fprintf(stderr, "%s: %s\n", argv[0], strerror(errno));
    }
    return -1;
}
```

## How shells respond

Interactive shells handle this error with a fallback. When a command name resolves to a file that fails with this value and has no recognized header, the shell runs the file as a shell script in a new subshell. That behaviour explains why a script without a shebang sometimes runs fine from a prompt but fails when a program calls execve directly. Programs that launch children themselves get no such fallback and must choose the interpreter explicitly.

Build systems are a frequent place for this error to appear. A cross-compiled tool copied into a test environment can fail with this value on its first run, and the message gives little hint about the architecture mismatch. Checking the file's type with a standard inspection utility before deploying it catches the problem early, and that costs far less than debugging a launcher that only looks broken.

Packaging tools can also introduce this error by stripping the interpreter line from a script during a rebuild. Running a quick check on every shipped script, to confirm that its first line still names an interpreter, catches the omission before a user does.
