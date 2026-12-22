# ENOPOLICY: Policy not found

ENOPOLICY reports that a named policy does not exist or has not been registered with the kernel, so the request to apply or query it cannot be satisfied.

The value is 103 on macOS, where the header comments describe it as a missing policy. Linux does not define this name, so code that needs it has to supply a fallback there. Nothing in the general POSIX set uses it, which means any program that sees the value is talking to a platform-specific interface.

## Where it appears

On macOS, policy-based kernel interfaces use the value to say that the policy named in a request has no registration. The request itself is well formed; the thing it refers to is absent. That is a different condition from a permission failure, which would say the caller is not allowed to use a policy that does exist.

Because the value is specific to one platform, the first question is always which interface produced it. A call into a policy framework, a sandbox profile loader, or a kernel query that accepts a policy name is the likely source. Read the documentation for that interface rather than assuming a general meaning.

## Telling the cases apart

Two situations look similar and need different responses. One is a name that was typed wrong or refers to a policy that was never installed. The other is a policy that exists but was not loaded in the current session, perhaps because a tool that installs it runs only at boot. The first is fixed by correcting the name. The second is fixed by loading the policy and then retrying.

A program can separate them by listing the available policies through the platform's query interface, when one exists, and comparing the requested name with the list. If no listing is available, log the exact name passed so the mismatch is visible in the output.

## Checking the value in Python

Python exposes the constant only where the platform defines it, so a safe lookup uses `getattr` with a default. The snippet below maps the value to a readable message without failing on Linux.

```python
import errno
import os

ENOPOLICY = getattr(errno, "ENOPOLICY", None)

def explain(err):
    if err.errno == ENOPOLICY:
        return "policy not registered: check the name and the load order"
    return os.strerror(err.errno)
```

The helper returns the standard text for every other errno, so it can sit in front of an existing error handler without changing its behavior.

## What to do in a program

Validate policy names before the request is sent. A configuration file that lists policies should be checked at load time, so the failure appears when the file is read rather than during a live request. When the request is part of a startup sequence, make the policy load an explicit step with its own error message.

Avoid falling back silently to a default policy when this error appears. The default may be less restrictive than the one the program intended, and the change would not show up in the logs. Stop, report, and let the operator decide.

## Mistakes to avoid

Hard-coding the number is one error, since it differs across platforms that define the name. Another is treating the value as a transient failure, which it is not, unless a load step is still running. The third is hiding it behind a generic "operation failed" message, which removes the one clue that points to the cause.

## Recording the policy source

Store the file or profile that a policy name came from in the program's log at startup. When the error appears later, that record narrows the search to one installation step, which is much faster than checking every name the program uses.
