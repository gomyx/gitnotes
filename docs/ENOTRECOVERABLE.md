# ENOTRECOVERABLE: State not recoverable

ENOTRECOVERABLE means that a shared object's protected state was left in a form that cannot be repaired, usually because the process that held a lock died while it was changing that state and nobody marked the state consistent.

The value is 104 on macOS and 131 on Linux, and the text is "State not recoverable" on both. The numbers differ, and on Linux 104 is a different error entirely, so log readers should look up names with the platform's own tools rather than trusting a bare number.

## How the state gets stuck

The error belongs to robust mutexes, which are a POSIX feature for locks that survive the death of their owner. When the owner dies while holding one, the next locker is told the owner is gone (EOWNERDEAD) and is expected to repair the protected data. If it cannot repair the data, or it releases the lock without marking the state consistent, the lock is made permanently unusable, and every later attempt returns ENOTRECOVERABLE.

The distinction is deliberate. Unlike a plain lock that can hang forever, a robust lock reports the problem, so the program has a chance to notice that the data is no longer trustworthy.

## Platform notes

Robust mutex support is a Linux and glibc feature in common use, and it is part of the POSIX threads specification. Check your platform's threading headers before relying on the attribute calls, because the set of functions that are available differs between systems. Where the functions do not exist, the program cannot receive this error through a robust mutex at all, and the design needs another way to detect a dead owner.

## Recovery pattern in C

The sketch below shows the sequence a careful program follows. Lock with the robust attribute, repair the data if the previous owner died, and mark the state consistent before unlocking.

```c
#include <errno.h>
#include <pthread.h>

int lock_shared(pthread_mutex_t *m, int (*repair)(void)) {
    int rc = pthread_mutex_lock(m);
    if (rc == EOWNERDEAD) {
        if (repair() == 0) {
            pthread_mutex_consistent(m);
            return 0;
        }
        pthread_mutex_unlock(m);
        return ENOTRECOVERABLE;
    }
    return rc;
}
```

The important line is the call to `pthread_mutex_consistent` after a successful repair. Skipping it, or returning without unlocking, produces the permanent state this errno describes.

## Checking the number from the shell

When a log shows a number and you need its name on the current machine, ask the system's own Python for the mapping. On macOS the command below prints the name for value 104, and on Linux the same command prints a different name, which is the reason to run it on the machine that produced the log.

```sh
python3 -c 'import errno; print(errno.errorcode[104])'
```

## Operational handling

Once a shared object returns ENOTRECOVERABLE, restarting the owning process is usually the only clean fix, because the state cannot be marked consistent after the fact. Before restarting, copy the object's data for later inspection if the data is valuable, since a restart may discard the evidence.

## Mistakes to avoid

Calling `pthread_mutex_consistent` without repairing the data hides the damage. Treating ENOTRECOVERABLE as an ordinary contention failure and retrying forever is the other common error. Both lead to a shared structure that returns wrong answers without any visible failure.
