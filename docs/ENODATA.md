# ENODATA: No message available on STREAM

ENODATA is the errno value for a read on a STREAMS device with no message waiting, and on Linux it is more widely known as the code for a missing extended attribute.

The value is 96 on macOS, where the strerror text is "No message available on STREAM". Linux uses 61 and the text "No data available". The two systems therefore disagree on both the number and the meaning in its most common use.

## The macOS meaning

On macOS, ENODATA belongs to the STREAMS family. A read or a getmsg-style call on a descriptor that has no queued message can return it when the caller asked not to wait. It is a normal, expected result for a polling loop, not a failure of the device, and the usual response is to wait for readability and try again.

The macOS kernel does not implement the full STREAMS stack, so you are unlikely to meet this value outside of code that was written for a STREAMS-capable system and then ported.

## The Linux meaning

On Linux, ENODATA is the return from the extended attribute calls when the named attribute does not exist. `getxattr(2)` and its variants set it, and a shell tool such as `getfattr` exits non-zero when the name is absent. There is no value for a generic "empty stream" on Linux in the same sense, so code that reads ENODATA on Linux should be read as an attribute question first.

This difference is the main reason the same errno name needs different handling per platform. A portable program keeps the two uses in separate code paths and never assumes that a bare ENODATA means one thing without knowing which call produced it.

## Checking for an absent attribute from the shell

The shell form below reads an attribute and distinguishes "not set" from other failures. The exit status of `getfattr` is the signal to test.

```sh
#!/bin/sh
# Prints the tag value, or "none" when the attribute is absent.
f="$1"
if out=$(getfattr --only-values -n user.tag "$f" 2>/dev/null); then
    printf '%s\n' "$out"
else
    printf 'none\n'
fi
```

The script treats every failure as absence, which is coarse. For production use, check the message on standard error, because a permission failure would otherwise look like a missing tag.

## Handling it in a program

Write the read path so that the absent case is a normal branch. Return a default or a flag, and reserve error reporting for failures that are not ENODATA. In C, compare the value with the symbol and check which call produced it. On macOS a non-blocking STREAMS-style read can return ENODATA while there is simply nothing yet, so the loop should back off and try again rather than exit.

## Mistakes to avoid

The most common error is mapping ENODATA to "end of file". It is not EOF; a stream can produce ENODATA and later produce data. The second mistake is copying Linux advice onto a macOS system or the reverse, which swaps attribute and queue semantics. Read the man page for the exact call, then choose the branch.

## Comparing the two platforms

The table below summarizes how the same name behaves on each system. Use it as a reminder when reading code that was written on the other platform, not as a substitute for the man pages.

| Aspect | macOS | Linux |
|---|---|---|
| Numeric value | 96 | 61 |
| Typical source | STREAMS read with no message queued | Extended attribute absent |
| Good response | Wait for readability, then retry | Treat as absent, use a default |
| Common mistake | Reading it as end of file | Reading it as a device fault |

The mapping is not symmetrical. A Linux program that understands ENODATA only as a missing attribute will misread a macOS STREAMS result, and the reverse holds too. The safest code keeps each call's handling next to the call, so the meaning is never inferred from the number alone.

## Logging the value

When a log line shows ENODATA, record the call name and the path or descriptor along with it. The number is ambiguous across systems, but the call name settles the question at once.
