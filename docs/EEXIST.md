# EEXIST: File exists (errno 17)

EEXIST is returned when a call that creates a new name, link, or object finds that the name is already taken, which makes the requested creation impossible without overwriting.

## Calls that report it

`open(2)` with both `O_CREAT` and `O_EXCL` returns EEXIST if the path already exists, and it does so even when the existing entry is a dangling symbolic link. Without `O_EXCL`, `open` with `O_CREAT` succeeds on an existing file and does not report EEXIST. `mkdir(2)` returns it when the directory name is already in use, whether by a directory or a regular file. `link(2)` returns it when the destination exists, and `symlink(2)` does the same. `mkfifo` and `mknod` report it for the same reason. `rename` does not return EEXIST on POSIX systems; it replaces the destination silently, which surprises people who expect the create semantics.

On macOS the numeric value and the message ("File exists") are identical, and `mkdir` is the call most people meet it through.

## Creating files without races

The check-then-create pattern is a known source of bugs. Testing whether a path exists and then creating it leaves a window in which another process can create the same name. Using `O_EXCL` closes that window, because the kernel performs the test and the creation as one step. The following C fragment creates a lock file only when it is absent.

```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int acquire_lock_file(const char *path)
{
    int fd = open(path, O_WRONLY | O_CREAT | O_EXCL, 0600);
    if (fd < 0) {
        if (errno == EEXIST) {
            fprintf(stderr, "%s is held by another process\n", path);
        } else {
            fprintf(stderr, "open(%s): %s\n", path, strerror(errno));
        }
        return -1;
    }
    return fd;
}
```

Note that `O_EXCL` has no effect unless `O_CREAT` is also set. The lock file is only a convention: a crashed process leaves it behind, so the caller needs a stale-lock policy of its own.

## Handling it in shell

Scripts meet EEXIST when a `mkdir` or `ln -s` target is already present. The `-p` flag on `mkdir` suppresses it for directories, while `ln -sf` replaces a link rather than failing. Use those options deliberately, because they hide the case where a regular file sits where the script expected a directory.

## When EEXIST is the expected answer

Idempotent setup code often treats EEXIST as success if the existing object is the right one. Confirm the identity before accepting it. A directory that already exists under the expected name may be owned by another user, have the wrong mode, or be a symbolic link pointing somewhere unexpected, so compare the file type and owner with `lstat` rather than trusting the name.

## Common mistakes

Calling `unlink` and then `open` with `O_CREAT` reintroduces the race that `O_EXCL` removes. Creating a temporary file with a predictable name in a shared directory allows an attacker to pre-create it, which is why `mkstemp` and `O_EXCL` on a random name are preferred. A deployment script that repoints a symbolic link with `ln -s` hits the same wall. Without `-f`, `ln` stops with "File exists" when the link name is already present. Forcing the replacement works, but it leaves a short window in which the link is missing. Creating the new link under a temporary name in the same directory and renaming it over the old one avoids that gap, because the rename replaces the entry in one step.

Finally, do not treat EEXIST from `rename` as a meaningful signal, since rename never returns it on POSIX systems. Use `link` followed by `unlink` if an atomic no-replace rename is required and the platform offers it.
