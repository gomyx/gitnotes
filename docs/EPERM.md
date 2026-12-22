# EPERM: Operation not permitted

EPERM is errno value 1, which a system call reports when the caller lacks the privilege or ownership that the requested operation demands, even though the named file or process exists.

## Which calls return it

Several families of calls produce this error. Ownership changes such as chown and chgrp return it to an unprivileged user who tries to hand a file to someone else. Signalling calls return it when the target belongs to a different user and the sender has no authority over it. Calls that alter system state, such as setting the system clock, changing process priorities below the allowed floor, or modifying certain protected attributes, return it as well. The strerror text on both Linux and BSD-derived systems is "Operation not permitted", so the message alone does not reveal which call failed.

## Typical causes

The most frequent cause is a process running without the needed privilege, but the error also appears when a file carries an immutable or append-only flag that blocks a change, even for its owner. Some sandboxes and mandatory access control policies deny operations and report them with this value. A program that sees EPERM after a call that normally succeeds should check whether a policy, a flag, or a changed effective user identifier is responsible before assuming a bug in the code.

## Telling it apart from EACCES

EACCES, permission denied, covers ordinary file access checks such as opening a file whose mode bits do not allow the requested use. EPERM is reserved for operations that depend on ownership or privilege rather than on mode bits alone. The distinction matters for diagnosis: an EACCES failure points at file modes and directory search rights, while an EPERM failure points at who is asking and what they are allowed to change.

## Handling it in C

Programs should look at errno immediately after a failed call and branch on the value they expect. The fragment below sends a termination request to a process and reports EPERM separately from other failures, because a different user owning the target is an ordinary situation to explain to the operator rather than a fault to retry.

```c
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <string.h>
#include <sys/types.h>

int request_stop(pid_t pid) {
    if (kill(pid, SIGTERM) == -1) {
        if (errno == EPERM) {
            fprintf(stderr, "no rights to signal pid %d\n", (int)pid);
        } else {
            fprintf(stderr, "kill failed: %s\n", strerror(errno));
        }
        return -1;
    }
    return 0;
}
```

## Retrying

Retrying an EPERM failure without changing anything is almost never useful, because the condition that caused it is a fact about identity or policy rather than timing. The right responses are to ask for the needed privilege, to run the operation as the owner, or to report the refusal clearly. Silent retry loops only delay the message and make logs harder to read.

Logging the identity under which the call ran is often the quickest way to resolve an unexpected refusal. Recording the effective user and group identifiers next to the failing operation shows at once whether the program ran as the expected account. When the identity is correct, the next check is the file's flags and any policy governing the operation, since those decide the outcome regardless of ownership.

Documentation for a command-line tool should name the privilege each operation needs. A short note beside each option tells the operator whether the failure they see is a configuration issue or an ordinary consequence of running without the right rights.
