# EBADF: Bad file descriptor

EBADF is errno value 9, the code a system call returns when the descriptor number it received does not refer to an open file, or refers to one that was opened without the access the call needs.

## Meaning

A file descriptor is a small integer that indexes the process's table of open files. The call fails with this value in two main situations: the number is not currently open at all, or it is open but was opened for a different purpose, such as writing to a descriptor that was created read-only. Both cases mean the program is using the number incorrectly, so retrying the same call is pointless. The error is a logic fault, and it is best found by tracing where the descriptor was opened and closed.

## Common causes

Closing a descriptor twice is a classic trigger. The first close releases the number, and the second close finds nothing there. Another is using a number after it was closed, when the table has not yet reused it for a new file. A program that inherits descriptors from a parent may also receive numbers it did not open and should not write to. Finally, opening a file read-only and then attempting to write through the same descriptor returns this value on every platform that follows the usual conventions.

## Reuse hazard

Descriptor numbers are recycled, which makes this error more dangerous than it first appears. After a close, the next open may return the same number for an unrelated file. A stale copy of the number held elsewhere then refers to the new file, and writes can land in the wrong place without any error at all. Clearing a stored number to a sentinel value on close is a simple defence, and it turns a silent corruption into an immediate and visible failure.

## Handling in JavaScript

Node-style runtimes report system errors as objects with a code property holding the errno name as a string. The helper below writes to a descriptor and maps this particular failure to a readable result, rethrowing anything else so that unexpected faults are not hidden.

```javascript
const fs = require('fs');

function safeWrite(fd, text) {
  try {
    fs.writeSync(fd, text);
  } catch (err) {
    if (err.code === 'EBADF') {
      return 'descriptor is closed or was opened read-only';
    }
    throw err;
  }
  return 'ok';
}
```

The function does not attempt to reopen the file, because the right response depends on what the caller intended to write and where.

## Diagnosing with descriptor listings

On systems that expose the open descriptors of a process through the file system, listing them for the failing process shows what is actually open at the moment of the error. Comparing that list with the program's own bookkeeping quickly reveals a double close or a leaked number. Adding a log line at each open and close, tagged with the descriptor value, is often the fastest way to find the mismatch when the listing is not available.

Test suites benefit from a simple guard. Wrapping each file handle in a small object that refuses use after close turns the silent reuse hazard into an immediate exception with a stack trace. The overhead is negligible for ordinary programs, and the first failing test usually points straight at the offending close.

Long-lived services often hold many descriptors at once. Auditing the set after each reload, and closing anything the new configuration no longer uses, keeps the table small and reduces the chance that a stale number is reused in the wrong place.
