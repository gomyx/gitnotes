# ENOATTR: Attribute not found

ENOATTR means that the extended attribute you named is not set on the file, and it is the macOS name for a condition that Linux reports as ENODATA.

The value is 93 on macOS. Linux does not define ENOATTR at all, so code that must build on both systems has to map one name onto the other.

## Which calls return it

On macOS, `getxattr(2)`, `fgetxattr(2)`, and `removexattr(2)` return ENOATTR when the named attribute is absent. `setxattr(2)` returns it when the caller asked for replacement with `XATTR_REPLACE` and nothing is stored under that name. `listxattr(2)` does not, because an empty list is a valid answer.

Linux's extended attribute calls (`getxattr`, `lgetxattr`, `fgetxattr`) return ENODATA for the same situation. Both systems use the same underlying meaning, so the difference is only in the number and the name.

## Why attributes go missing

An attribute is missing for ordinary reasons, and the absence is usually information rather than a failure. Copying a file between volumes often drops attributes the destination cannot store. Archive tools that do not preserve extended attributes will produce copies without them. On macOS, the quarantine marker that downloaded files carry is an attribute, and a file that was never downloaded, or was copied by a tool that strips it, simply has no such entry.

Attributes can also be set by a different user account or a different process, and you may read them back only if you have permission to see them.

## A portable check in C

The cleanest approach is a compatibility macro at the top of the source file. The code below treats a missing attribute as a normal result and reports any other error.

```c
#include <errno.h>
#include <sys/xattr.h>

#ifndef ENOATTR
#define ENOATTR ENODATA
#endif

/* Returns the attribute length, 0 if the attribute is absent, or -1 on error. */
ssize_t read_tag(const char *path, const char *name, char *buf, size_t cap) {
    ssize_t n = getxattr(path, name, buf, cap, 0, 0);
    if (n < 0) {
        if (errno == ENOATTR) return 0;
        return -1;
    }
    return n;
}
```

The macOS form of `getxattr` takes two extra trailing arguments, a position and an options word, which is why the call above passes `0, 0`. Linux takes only four arguments, so a shared file needs a second wrapper or a preprocessor branch. Do not paste the call above unchanged into a Linux build.

## Python and the shell

Python's `errno.ENOATTR` exists only on macOS, so write `getattr(errno, "ENOATTR", errno.ENODATA)` if you need the name. The `os.getxattr` function is only provided by the Linux build of Python, so a script that must run on macOS has to use another route, such as the third-party `xattr` package or a call through `ctypes`. From the shell, `xattr -l path` lists the attributes on a file, and an absent name simply does not appear in the output.

## Mistakes to avoid

Treating ENOATTR as fatal is the most common error. A missing attribute is the normal state for most files, so a read should first check for ENOATTR and continue. Also do not try to create the attribute by calling the set function after an ENOATTR from a read; check the caller's intent first, because quarantine and provenance attributes are meant to be left alone by most tools.

## Listing what is present

Before reading a single name, it helps to see which names a file carries. On macOS, `xattr -l` prints every name with its value in hexadecimal, and a name that the code expects but that does not appear is the same situation as an ENOATTR return. On Linux, `getfattr -d` prints the names set under the user namespace by default. The two tools use different defaults for which namespaces they show, so a file that looks empty on one system may hold attributes in a namespace the other tool hides.

Keep the listing step out of hot paths. Reading each name in turn is slower than asking once for the full list, and the list gives a better diagnostic when a lookup fails.
