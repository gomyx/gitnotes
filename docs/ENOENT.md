# ENOENT: No such file or directory

ENOENT is errno value 2, returned when a path names something that does not exist at the moment the system call examines it, which is why it is one of the most frequent failures programs meet.

## Calls that produce it

Path-based calls such as open, stat, rename, unlink, and execve return ENOENT when any component of the path is missing. Creating a new directory fails the same way when its parent directory is absent, because mkdir does not build intermediate levels. Renaming or linking to a path whose parent has vanished also produces this result. The message is identical on Linux and BSD-derived systems, which makes it a dependable thing to test for.

## Common causes

A typographical error in a file name is the simplest explanation, but relative paths cause just as many failures. A relative name is resolved against the current working directory of the process, which may differ from the directory the program was started from or the one the developer had in mind. A dangling symbolic link also yields ENOENT when the program follows it, even though the link itself exists. Finally, another process may remove the file between a check and the use that follows it, a race that a separate existence test cannot prevent.

## Raising and catching it in Python

Python converts this errno into the FileNotFoundError subclass of OSError. Code that wants a default in place of an error can catch that exception, or it can inspect the errno attribute of a broader OSError. The example below returns an empty result for a missing configuration file and re-raises everything else.

```python
import errno

def read_config(path):
    try:
        with open(path, "rb") as fh:
            return fh.read()
    except OSError as exc:
        if exc.errno == errno.ENOENT:
            return b""
        raise
```

Checking the errno attribute rather than the exception class keeps the code correct if a related error with the same number arrives through a different path.

## Creating missing parents

Before writing a file into a nested location, a program should create the directories above it. Calling a create function on a path whose parent is absent fails with this errno, so the parent must exist first. Creating directories that already exist should be tolerated, since creating them again returns a different error that a careless check might misread as this one.

## Dangling links and lstat

To inspect a symbolic link without following it, use the calls that operate on the link itself. The stat family follows links and reports ENOENT for a dangling one, whereas lstat describes the link and succeeds. A tool that copies a tree of links needs the non-following variant, or it will mistake an intact but broken link for a missing file.

Race conditions deserve their own handling. Checking that a path exists and then opening it leaves a window in which the file can disappear. The safer order is to attempt the open directly and treat ENOENT as the answer. Where a program must create a file only when it is absent, the exclusive create flag is the reliable tool, because the check and the creation then happen as one step inside the kernel.

Build tools that write generated files should create a fresh staging directory for each run. Removing stale outputs first avoids a class of failures where a step expects a file that an earlier, abandoned run was supposed to produce.
