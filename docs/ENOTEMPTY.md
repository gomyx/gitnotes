# ENOTEMPTY: directory not empty (errno 66)

ENOTEMPTY is returned when a call tries to remove or replace a directory that still contains entries, so the operation stops before it deletes anything.

## Values

BSD-family numbering uses 66, with the message "Directory not empty". Linux uses 39 for the same symbolic name. Scripts that match on the message text break across systems, so compare against the errno value from the host where the script runs.

## Which calls return it

rmdir fails with it on any directory that has entries other than dot and dot-dot. rename fails with it when the destination is a non-empty directory, which catches people who expect rename to replace a directory the way it replaces a file. Higher-level removal routines surface it when another process creates a file inside the directory during the delete, because the last rmdir finds the directory no longer empty.

## Finding what blocks the delete

Before removing a tree, list what is in it. The shell script below prints the entries in a directory and exits nonzero if the directory still has anything in it, which is a quick check that deletes nothing.

```sh
#!/bin/sh
# Exit 0 if DIR is empty. Otherwise list its entries and exit 66, the BSD-family value.
dir="$1"
if [ -n "$(ls -A "$dir" 2>/dev/null)" ]; then
    ls -A "$dir"
    exit 66
fi
exit 0
```

The status 66 is the BSD-family number. On Linux the same condition would be 39, so if you port the script, use the local value or compare against the entries instead of the number.

## Races during cleanup

Another process may write a file between your check and your rmdir. The rmdir call stays safe because it fails atomically, so the worst case is a failed cleanup followed by a retry, not lost data. Build cleanup loops around the call itself rather than around the check, since the check can be stale the moment it returns.

## Forcing a removal

A recursive delete clears a tree in the right order and avoids this error for you. Use it only on paths you created, and check that the path variable is not empty before running it, since an empty variable can widen a cleanup into something far larger than intended. Quote the variable every time, so that a path with spaces stays one argument.


If the directory holds entries you did not expect, stop and find out why before deleting anything. A leftover lock file, a partially finished write from another job, or a mount point that was never unmounted all produce this error, and a recursive delete would destroy evidence of the problem along with the directory.

## Accepting either result on rename

POSIX allows rename to report either ENOTEMPTY or EEXIST when the destination is a non-empty directory, so the value you see depends on the file system and the system. A caller that replaces a directory should accept both values as the same condition, and treat any other errno as a real failure. Checking for only one of them makes the code pass on one host and fail on another.


When a directory refuses to empty, something still holds a file open inside it. The lsof tool with the +D option lists open files under a path, which exposes a process that is still writing. The check is slow on large trees, so run it against the specific directory and not the whole disk.


A removal script should delete entries before the directories that contain them. The find utility with the -depth and -delete options visits children first on both families, so a single pass clears a tree without triggering this error on the parents.
