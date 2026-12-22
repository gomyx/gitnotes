# EACCES: Permission denied (errno 13)

EACCES means the kernel refused an operation because the calling process lacks the access rights that the object's permission bits, ACLs, or a mandatory policy require for that operation.

## Where it comes from

Path-based calls are the usual source. `open(2)`, `creat`, `stat` on a path with a non-searchable directory in the middle, `unlink`, `rename`, `mkdir`, `chdir`, and `execve` can all return EACCES. The failing component is often a parent directory rather than the file itself: a process needs execute (search) permission on every directory along the path, and write permission on the directory to create or remove entries in it.

Socket calls use EACCES too. `bind` to a port below 1024 on Linux without the appropriate capability returns EACCES, while `connect` may return it when a firewall or SELinux policy forbids the destination. Some `ioctl` requests return it when the caller opened a device read-only.

On macOS the same numeric value covers the same situations, and some system-level sandboxing rules can produce it for access that the mode bits would otherwise allow. Do not assume a `chmod` fixes every EACCES.

## Checking the cause

Walk the path. Each directory from the root to the target needs `x` for the user, and the final directory needs `w` before a create or delete will succeed. Ownership and group membership matter as much as the mode bits. When the cause is not obvious, check the effective identity rather than the one you expect:

```sh
id -u
namei -l /var/lib/app/data/cache.db
ls -ld /var/lib/app /var/lib/app/data
```

`namei -l` prints the mode of every component, which makes a missing execute bit on an intermediate directory easy to spot.

## Handling it in Python

Python raises `PermissionError`, a subclass of `OSError`, with `errno` set to `errno.EACCES`. Catch that specific subclass instead of the broad `OSError`, so disk-full and other failures still surface.

```python
import errno
import os

def open_config(path):
    try:
        return open(path, "rb")
    except PermissionError as exc:
        if exc.errno != errno.EACCES:
            raise
        # Fall back to a per-user location the process may write to.
        fallback = os.path.expanduser("~/.config/app/settings.ini")
        return open(fallback, "rb")
```

## Design choices that prevent it

Do not hard-code paths under system directories for files the program writes at run time. Use `XDG_STATE_HOME` or a similar per-user location, and create directories with the mode you intend. Avoid running daemons as root only to bind a low port; bind a high port and let a front-end handle the rest, or grant the single capability needed.

Be careful with `chmod 777` as a fix. It removes the protection without addressing the ownership problem that usually caused the denial, and it hides the real misconfiguration from the next person who reads the deployment notes.

## Telling it apart from EPERM

EPERM means the operation is not permitted for a reason that is not about the file's access rights, such as an attempt to change the owner of a file you do not own when the system forbids it, or an operation that requires a capability you lack. EACCES is about the access mode. When you see EACCES, the fix is almost always in the permissions or the path; when you see EPERM, look at ownership rules, capabilities, and immutable flags instead.
