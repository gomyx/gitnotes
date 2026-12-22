# ENOTDIR: Not a directory (errno 20)

ENOTDIR is returned when a path component that must be a directory turns out to be something else, such as a regular file, a symbolic link to a file, or a device node.

## How the kernel walks a path

Resolving a path means reading each component in turn, and every component except the last must name a directory for the walk to continue. If the kernel finds a non-directory where a directory was required, it stops and reports ENOTDIR. The last component is treated differently: calls that expect a directory there, such as `opendir`, `chdir`, or `rmdir`, return ENOTDIR when that final entry is a file. Calls that accept any file type, such as `stat`, succeed on the final component and only fail on the intermediate ones.

The error is about the shape of the path, not about permissions. A file named `config` in the middle of `/etc/app/config/settings.ini` produces ENOTDIR for the whole lookup, even though the file itself is readable.

Some interfaces give it a different meaning. `opendir` and `readdir` on a file return ENOTDIR. `rename` returns it when a directory is replaced by a non-directory, or the reverse, and `mkdir` returns it when a component of the requested path is a file. On macOS the number and message are the same.

## Common causes

A script assumes a directory exists but a previous run created a file with that name. A tool writes `output/part-1` before `output` has been created as a directory. A path built by string concatenation includes an extra suffix so that the final component is treated as a parent. A symbolic link was retargeted to a file. Each of these produces ENOTDIR at a specific component, which is why the path should be inspected one component at a time.

## Locating the offending component

Walk the path and report the first component that is not a directory. In Python, `os.path` makes this straightforward:

```python
import os

def first_non_directory(path):
    """Return the first existing prefix of path that is not a directory."""
    parts = []
    current = os.path.abspath(path)
    while True:
        head, tail = os.path.split(current)
        parts.append(tail)
        if not head or head == current:
            break
        if os.path.exists(head) and not os.path.isdir(head):
            return head
        current = head
    return None
```

The function returns the offending prefix so the message can name it rather than the whole path. It checks existence first, so a missing parent (ENOENT) is not mistaken for a file.

## Preventing it in shell

`mkdir -p` creates missing parents and does not fail when the directory already exists, but it still fails with ENOTDIR if a component is a regular file. Check with `test -d` before writing into a directory that a previous step should have created. A script that exits early on a failed `test` is much easier to debug than one that writes a partial tree and then fails midway.

## Handling it in code

Programs that accept user-provided paths should validate them before opening anything. Reject paths whose components are files, and do not silently create a file where a directory was expected. When the program owns the layout, create the full directory tree at startup and fail loudly if any component is wrong, rather than discovering the problem during a later write.

## Keeping it apart from neighbouring errors

ENOENT means a component does not exist at all. EISDIR is the reverse case: the caller expected a file and got a directory. ENOTDIR is specifically about a non-directory sitting where a directory belongs. When the error appears, look at the offending component's type with `stat -c %F` before changing any code, because the fix is almost always to correct the layout or the path, not to change how the call is made.
