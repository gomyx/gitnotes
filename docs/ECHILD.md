# ECHILD: No child processes

ECHILD is errno value 10, reported by the wait family of calls when the caller has no unwaited child process matching the request, so there is nothing for it to collect.

## When wait calls return it

Calls such as wait and waitpid return this value when the named child does not exist, has already been collected, or is not a child of the caller at all. Asking to wait for any child when none remain also produces it. The condition is about bookkeeping: the parent-child relationship is what the kernel tracks, and the call is a request to reap a particular entry from that record. Once an entry has been reaped, a second request finds nothing and reports this value.

## Causes

The most common cause is waiting twice for the same child, often because two code paths each assumed they owned the reaping. Another is a process that set its handling of the child-exit notification to be ignored. On systems that honour that setting, the kernel reaps the children automatically, and a later explicit wait then reports this error because there is no entry left to collect. A third cause is a pid taken from a file that refers to a process the caller never started, which is not a child at all and cannot be waited for.

## Handling it in Python

Python raises ChildProcessError for this condition, and that exception is an OSError whose errno attribute holds the same value. The helper below returns the exit code when a child can be collected and returns None when there is nothing to collect, which lets the caller decide whether the situation matters.

```python
import os

def reap(pid):
    try:
        _, status = os.waitpid(pid, 0)
        return os.waitstatus_to_exitcode(status)
    except ChildProcessError:
        return None
```

The function assumes the status value describes a normal termination or a signal, which is what waitstatus_to_exitcode expects. A child that was stopped rather than terminated would need the wait call's flags adjusted.

## Avoiding double reaping

The cleanest design gives each child exactly one owner. The code that starts a process should also be the code that waits for it, and any other part of the program should receive the result rather than calling wait itself. Passing the process object or a completion future around keeps that rule visible, and it removes the race between two collectors that both think they should act.

## Interaction with ignored exit notifications

Setting the exit notification to be ignored is a convenient way to avoid zombie entries, but it makes every later wait call fail with this value. A program that needs the exit status must not rely on that setting. Restoring the default before starting children, or handling the notification explicitly, keeps the status available while still preventing lingering entries from building up.

Tests that spawn children should assert the exact number of waits they expect. A test that waits once and then waits again will show the second call failing with this value, which documents the contract clearly. Asserting the outcome of the second wait, rather than ignoring it, keeps the reaping logic honest as the code changes over time.

Logging each reaped child with its identifier and exit code makes a double wait easy to spot later. A duplicate entry in the log points straight at the second collector, which otherwise hides behind the error it produces.
