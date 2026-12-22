# ENOTSUP (Operation not supported, errno 45)

ENOTSUP is the generic refusal an object gives when the requested feature simply is not implemented there, such as extended attributes on some filesystems.

## Values and aliases

The value is 45 on macOS and 95 on Linux. On Linux, ENOTSUP and EOPNOTSUPP share the number 95, so either name matches the same error. POSIX allows the two to differ, and a program that tests only one name is still correct on Linux but could miss the error on a system that separates them. Testing for both is the portable habit.

## Where it comes from

The most common source is extended attributes. Setting or reading an attribute such as user.comment on a filesystem that has no attribute support returns this error. Filesystems that store metadata in a fixed layout, or network mounts that do not forward attributes, behave this way. The refusal says nothing about permissions, so retrying with different credentials will not help.

Other calls report the same condition when a backend lacks an optional function. Some device drivers and some file operations on special filesystems reject requests they do not implement. The meaning is always that the target does not provide the feature, not that the request was malformed.

## Checking a filesystem from the shell

A quick probe tells whether user extended attributes work on a given mount. The command below creates a temporary file, tries to set an attribute, and reports the failure. It uses setfattr, which is part of the attr tools on Linux, and it cleans up after itself.

```sh
f=$(mktemp) && setfattr -n user.probe -v 1 "$f" 2>/dev/null \
  || echo "user xattrs refused on this filesystem"
rm -f "$f"
```

On macOS, the same test uses the xattr command, whose options differ. The point of the probe is to learn the answer before the program depends on it, so either form is acceptable as long as it runs on the target system.

## Handling in C

Treat ENOTSUP as a capability result, not a failure of the whole operation. A backup tool that copies attributes can skip them when the destination refuses, record that fact, and carry on copying file contents. Returning an error for the entire file would make the tool useless on any filesystem without attribute support.

## Handling in Python

Python's os.setxattr and os.getxattr raise OSError with errno set to ENOTSUP where the platform reports it. A typical handler catches the error, logs the skipped attribute once per mount, and continues. Matching errno.ENOTSUP and errno.EOPNOTSUPP together keeps the handler correct on both systems, because the module exposes both names.

## Avoiding a silent loss

Skipping attributes quietly can lose metadata without anyone noticing. Keep a count of skipped attributes and report it at the end of a run, so the operator knows that some metadata did not travel.

## Mount options and older filesystems

On some older Linux filesystems, user extended attributes needed an explicit mount option before they could be set. Mounting with the option enabled removes the refusal. Defaults differ across filesystems and kernel versions, so the only reliable answer comes from testing the mount in question. The probe shown earlier answers it directly, and it should run in the same environment as the program.

## Network filesystems

Network mounts often forward only a subset of operations to the server. An attribute request that the protocol does not carry returns this error, even though the local kernel would support it on a native filesystem. Copy tools that move data across such mounts should expect the refusal and decide per attribute whether it matters.

## Distinguishing from permission errors

A refusal caused by the filesystem is independent of who runs the program. Changing user, adding capabilities, or running as root does not change the outcome, which helps separate it from the permission errors the same calls can return. If the same attribute works from a different mount point of the same device, the cause is the mount, not the file.
