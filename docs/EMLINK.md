# EMLINK: Too many links (errno 31)

EMLINK is returned when creating another hard link would push an inode's link count past the maximum its filesystem can record.

## What a link count is

Every directory entry that names an inode contributes one to its link count, and the inode records the total. A regular file normally has a count of one. Each hard link made with `link(2)` adds one, and each removal subtracts one. An inode is freed only when its count reaches zero and no process holds it open. The count is stored in a fixed-width field on disk, so it has a ceiling. Calls that add a name to an existing inode, principally `link`, return EMLINK when the ceiling would be exceeded.

Directories are a special case. Each subdirectory adds a `..` entry that refers back to its parent, so a directory's link count grows with its number of child directories. A directory with a very large number of subdirectories can therefore reach the ceiling even though no hard link was ever made to it by hand. Creating a subdirectory with `mkdir` can return EMLINK for this reason on some filesystems.

The numeric limit depends on the filesystem. Traditional layouts allow tens of thousands of links to one inode, and some modern filesystems allow far more or effectively unlimited counts. Do not hard-code a number; check the filesystem type and its documentation when a real limit matters.

On macOS the errno and the concept are the same, and the limit again depends on the volume format.

## Finding the inode and its count

`stat` shows the link count directly:

```sh
stat -c '%h %i %n' /srv/shared/config.json
```

The three fields are the link count, the inode number, and the name. A large count on an ordinary file is unusual and worth investigating. To list every name that shares the inode, use `find` with the inode number, limited to the filesystem:

```sh
find /srv/shared -xdev -inum 1234567 -print
```

The `-xdev` option keeps `find` on one filesystem, which matters because inode numbers repeat across filesystems.

## Creating many links in C

A tool that makes hard links in bulk, such as a deduplicator or a snapshot builder, should treat EMLINK as a signal to start a new target rather than as a fatal error. The function below links a file under a new name and, when the limit is reached, creates a fresh copy and continues.

```c
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int link_or_copy(const char *existing, const char *newname)
{
    if (link(existing, newname) == 0)
        return 0;
    if (errno != EMLINK) {
        fprintf(stderr, "link %s -> %s: %s\n",
                existing, newname, strerror(errno));
        return -1;
    }
    /* The inode is full: duplicate the content into a new inode
       and let the caller record it as a separate target. */
    fprintf(stderr, "%s has too many links; creating a copy\n", existing);
    return -2;
}
```

The distinct return code lets the caller perform the copy with its own buffering and verification, rather than burying the decision in a helper.

## Deduplication and its limits

Hard-link-based deduplication is attractive because it saves space without changing any path. Its weakness is exactly this limit. A tool that links many identical files to one inode will eventually hit the ceiling, and the resulting copies break the uniformity it was trying to create. Cap the number of links per inode in the tool, and record each group so that the copies can be recognised later. Reflinks, where the filesystem supports them, avoid the inode-level ceiling because each file gets its own inode that shares blocks.

## Directories with too many subdirectories

When a directory reports EMLINK on `mkdir`, check how many subdirectories it holds. Spreading them across a deeper hierarchy, such as two-character prefix directories, keeps each directory's link count small. Hash-based layouts for caches and object stores use this approach for exactly this reason.

## Relation to nearby errors

EMLINK is about the count of names for one inode. EXDEV concerns links across filesystems, which is a different restriction, and EEXIST concerns a name that is already taken. A link that fails with EMLINK is not corrupted and can be retried after some names are removed or the content is placed in a new inode.
