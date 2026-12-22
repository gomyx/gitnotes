# EFTYPE: a file exists but its type or format is wrong for the operation

EFTYPE is the errno value for a request that names a real object whose kind or internal format the operation cannot accept, such as handing a directory to a loader that expects a regular file.

## Number and name

On macOS the constant is 79, and the header describes it as "Inappropriate file type or format". Linux has no EFTYPE symbol. Its number 79 is ELIBACC, which means a required shared library cannot be accessed. Code that compares against 79 by hand will misread Linux results, so compare against the symbol and let the header decide the value.

## Where you are likely to see it

The error is most often seen through tools and frameworks that open files on behalf of a caller, where a format check fails after the file has been found. The raw system calls that open, read, and stat a file normally return other values for a wrong type, such as EISDIR when a directory is opened for writing. Treat EFTYPE as a signal that a higher layer rejected the content, and look at what that layer expected.

## Causes that show up repeatedly

- A path that points at a directory, a device node, or a socket where a regular file is required.
- A file whose header or magic bytes belong to another format, often after a download was saved under the wrong extension.
- A compressed or archived file passed to a reader that expects the uncompressed form.

The cheapest check is to identify the file before opening it. Most formats begin with a fixed byte sequence, so a short read can settle the question without loading the whole file.

## Python: rejecting the wrong format early

The function below reads the first bytes of a file and compares them against the magic number of the format a caller expects. It refuses the file before any heavier parsing starts:

```python
import os

def require_gzip(path):
    if not os.path.isfile(path):
        raise IsADirectoryError(f"not a regular file: {path}")
    with open(path, "rb") as fh:
        magic = fh.read(2)
    if magic != b"\x1f\x8b":
        raise ValueError(f"{path} is not gzip data")
    return path
```

Raising a ValueError keeps the message readable. If the caller needs an errno, the code can raise OSError with the EFTYPE constant, but only when the platform defines it.

## Handling it in C

In C, check for the symbol with #ifdef EFTYPE before comparing errno, then fall back to a generic message. Read the first bytes with read() and compare them with the expected signature. Keep the check close to the open call so the file descriptor is not left in an unknown state.

## Handling it in Python with errno

Use getattr(errno, "EFTYPE", None) so the code runs on Linux, where the attribute is absent. Catch OSError and compare the errno attribute against that value. Include the path and the type you expected in the message. An error that says only "wrong format" tells the reader nothing about what to fix.

## A small fixture for tests

A test for the format check needs three inputs: a real file of the expected type, a file with a similar extension but different contents, and a directory with the same name pattern. Running the check against each one confirms that the rejection happens before any parsing and that the message names the path. Keep the fixtures tiny, since a format check reads only the first bytes, and store them next to the test so a reader can see exactly what was rejected and why.
