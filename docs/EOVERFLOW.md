# EOVERFLOW: a result is too large for the type that was asked to hold it

EOVERFLOW is the errno value returned when a value computed or read by the system cannot be represented in the data type the caller supplied, most often a file size that does not fit a 32-bit field.

## Number and name

On macOS the constant is 84 with the text "Value too large to be stored in data type". On x86-64 Linux the same name is 75, and the number 84 there is EILSEQ, which means an illegal byte sequence. The symbol exists on both systems, so source code can name it directly. Only the numbers differ, which is a reason to never record errno values as raw integers in logs that might be read on another platform.

## Where it is returned

The classic case is stat() or a related call that fills a structure whose size field is too narrow for the file. A program compiled with 32-bit file offsets can hit this on a file larger than two gigabytes, while the same program built with large-file support reads it without trouble. Some functions that convert a value into a fixed-width integer also report the overflow this way, although a language-level conversion in a high-level language may raise a different error.

## Typical causes

- A 32-bit build that does not enable 64-bit file offsets.
- A size or count stored in an int where the source uses a 64-bit type.
- A library call that converts a large timestamp or inode number into a narrower field.

On a 64-bit macOS build the offset type is wide enough for files in practice, so the error usually points at an older interface or a mixed build rather than at the file itself.

## Checking the width in C

Before depending on a wide type, measure it. The program below prints the width of the offset type, then calls stat() on the path and prints the size the kernel reports:

```c
#include <errno.h>
#include <stdio.h>
#include <sys/stat.h>
#include <sys/types.h>

int main(int argc, char **argv) {
    struct stat st;
    printf("off_t bits: %zu\n", sizeof(off_t) * 8);
    if (argc < 2 || stat(argv[1], &st) != 0) {
#ifdef EOVERFLOW
        if (errno == EOVERFLOW)
            fprintf(stderr, "size does not fit the build's types\n");
#endif
        return 1;
    }
    printf("size: %lld\n", (long long)st.st_size);
    return 0;
}
```

## Handling it in Python

Python integers are unbounded, so a plain open or stat does not produce this error. It appears when Python calls into a wrapper that uses a fixed width. Catch OSError and compare the errno attribute with getattr(errno, "EOVERFLOW", None). Include the file path in the message, because the failing size is usually the only clue the user has.

## Fix

Rebuild with 64-bit file offsets, and use the wide variant of the file interface where one exists. Confirm the fix by checking the offset width at runtime, not by trusting the build flags.

## The 2038 limit

A 32-bit time_t stores seconds since 1970 in a signed 32-bit field, which runs out in January 2038. A time conversion that receives a later timestamp can fail with this error on a 32-bit build, while a 64-bit build keeps working. Newer 32-bit ABIs widen time_t for that reason, so a mixed fleet can disagree about the same file's timestamp. When a timestamp is stored in a file, record it in a fixed 64-bit field so the value does not depend on the build that wrote it.

## Choosing wide types in new code

New code that handles file sizes or offsets should use the platform's offset type from the start, rather than an int. Passing offsets through a function that takes a narrower integer keeps the overflow hidden until a large file arrives. A test with a sparse file of a few gigabytes exercises the wide path cheaply, since the file occupies little real disk space while its reported size is large.
