# EPROCLIM: too many processes (errno 67)

EPROCLIM is a BSD-family error that reports a process-count limit, and it shows up in the headers and tables of that family far more often than in everyday programs.

## Values and where the name lives

BSD-family numbering uses 67, with the message "Too many processes". Linux does not define a constant with this name, so Python's errno module on Linux builds has no EPROCLIM attribute. Code that refers to errno.EPROCLIM must check for it first, or it will fail with an AttributeError on the wrong host. Use getattr with a default when the code has to run on both families.

## Where a process limit applies

Process counts are limited through per-user limits, and a request for a new process can fail when the user has reached the limit. On BSD-family systems the limit that governs process creation is the one that matters for fork and its relatives. I could not confirm from memory which exact system call returns this value on every BSD variant, so do not assume that one particular call is the source. The safest reading is that the error means "the process table or the per-user quota is full" and that the caller should back off.

## Checking the limit from Python

The snippet below reads the soft and hard process limits with the resource module, which is available on Unix-like systems. It does not depend on the errno constant, so it runs even where EPROCLIM is undefined, and it tells you how much headroom the current user has before a fork can fail.

```python
import resource

def process_headroom() -> tuple[int, int]:
    soft, hard = resource.getrlimit(resource.RLIMIT_NPROC)
    return soft, hard
```

The soft value is the one that enforces the limit for the running process. The hard value is the ceiling the user may raise the soft value to without privileges. Infinity may appear in either position on some systems, so compare against resource.RLIM_INFINITY before doing arithmetic on the numbers.

## Diagnosing the failure

Count the processes your user owns before blaming the limit. A worker pool that forks per request, or a child that never exits because nothing reaps it, will fill the quota over time. Reaping children with wait, and bounding the size of the pool, fix most cases. Raising the limit only moves the ceiling, so the leak stays and the failure returns later with a higher count.

## Writing the caller

Handle this error as a retryable condition with a short delay and a cap, because processes exit on their own and the count drops. Do not loop tightly, since each attempt competes with the processes that are already running. If the failure persists after the cap, report it as a capacity problem and include the process count in the message, so that the next person can see whether the number is climbing.


The ps utility lists processes by owner, so `ps -u "$USER" | wc -l` gives a quick count of what the current user is running, which is the number to compare against the soft limit. Run it while the failure is happening, not after a restart, because the restart clears the very processes that caused it. A count that climbs steadily between runs means something is forking and never being reaped, and a flat count near the limit means the workload simply needs more headroom.

## Zombies and orphaned children

A child that has exited but was never waited on stays in the process table as a zombie, and it still counts against the user's quota. A parent that forks workers and never calls wait, or that ignores SIGCHLD and never reaps, will slowly fill the table with these entries. The cure is in the parent: call wait for every child it creates, or install a handler that reaps them as they finish. Killing the zombies does nothing, since they are already dead and only their parent can release them.
