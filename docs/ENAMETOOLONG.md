# ENAMETOOLONG: file name too long (errno 63)

ENAMETOOLONG means a path, or one component of it, is longer than the file system or the system allows, so the call is rejected before any file is touched.

## Values

BSD-family numbering uses 63, with the message "File name too long". Linux uses 36 under the same symbolic name. The limits behind the error are two separate numbers: one for a single component between slashes, and one for the whole path string. They differ by system and by file system, so a path that works on one volume can fail on another.

## Which limit was hit

The component limit applies to each name between slashes. The path limit applies to the full string handed to the kernel, including the directory prefix. A path can fail on either one, and the error message does not say which. Measure the longest component first, because a long directory name is the usual culprit in generated trees, and a deep chain of short names is the usual culprit when the total length is the problem.

## Where people hit it

Build systems and unpacking tools that nest directories deeply hit it most. Tools that encode a full hash, a URL, or a timestamp chain into a file name hit it next. Copying a tree to another file system is a quieter trigger: the copy can fail partway when the destination has a smaller component limit than the source, leaving a directory that is only partly populated.

## Checking ahead of time

Python can ask the file system for its component limit with os.pathconf and the PC_NAME_MAX name. The function below checks every component of a proposed path against that limit before the program tries to create anything.

```python
import os

def check_names(target: str, parent: str = ".") -> None:
    limit = os.pathconf(parent, "PC_NAME_MAX")
    for part in target.split(os.sep):
        size = len(part.encode())
        if size > limit:
            raise ValueError(f"component of {size} bytes exceeds {limit}")
```

The check counts bytes, not characters, because the limit is measured in bytes. A name with accented characters can exceed the limit while looking short on screen, and a check that counts characters will pass it. Run the check against the destination volume, not the source, when you copy between volumes.

## Handling a failure

When an open or mkdir fails with this error, shorten the name deterministically rather than truncating it at random. A stable scheme keeps the mapping reversible: keep a readable prefix, then append a short hash of the full name, and store the full name in an index file next to the data. Log the original path along with the error, so the shortened name can be traced back to its source by someone reading the logs later.

## Avoiding the problem at the source

Keep generated names short from the start, and put long identifying data into a file's contents or an index instead of its name. Limit how deep the tree can nest, since each level adds to the path length even when each name is short. A small naming policy written down once is cheaper than repairing a build that has been silently failing on one machine for a month.


The POSIX getconf utility reports the limits for the file system that holds a given path. Running `getconf NAME_MAX /tmp` and `getconf PATH_MAX /tmp` prints the component and path limits for that volume, which is the quickest way to find out what a particular machine will accept before a build fails on it.
