# ENOSYS: the requested function is not implemented here

ENOSYS is the errno value a system call or library routine returns when the kernel or runtime does not provide the operation that was asked for, even though the call itself is well formed.

## Numbers and names

macOS defines the value as 78 with the text "Function not implemented". On x86-64 Linux the same name is 38, and the number 78 there belongs to EREMCHG, a remote address change error. Both systems use the identical symbol, so source code can reference it directly, but any hard-coded number must be avoided.

## Where it appears

A kernel returns ENOSYS when it receives a system call number it does not implement. In practice that happens when a binary built against a newer system is started on an older one, when a feature is compiled out of a kernel, or when a sandbox intercepts a call and reports it as unsupported. Libraries can also raise it for an entry point they stub out. Some platforms define optional operations that a particular file system or driver simply does not provide, and those return the same value.

## Sandboxes on Linux

Container runtimes and seccomp profiles commonly block specific system calls by returning an error code rather than killing the process. Several default profiles use ENOSYS for calls they do not want programs to make, which means a program can see this error even on a current kernel. The fix there is in the profile, not the program, but the program can decide whether to fall back.

## Probing for support

Rather than inferring support from the version string, check the feature itself when you can. Version numbers mislead when a vendor backports or disables a function. The shell below reads the release of the running system and the kernel release so you can record both in a bug report:

```sh
#!/bin/sh
case "$(uname -s)" in
  Darwin) sw_vers -productVersion ;;
  Linux)  uname -r ;;
esac
uname -m
```

## Handling it in Python

Python raises OSError with errno ENOSYS when a wrapped call is missing on the platform. Compare the attribute with errno.ENOSYS, which is always defined. A common pattern is to try the modern call first and fall back to an older one on this error. Keep the fallback narrow, because catching every OSError would hide real failures such as permission problems.

## Handling it in C

Check the return value, then errno, and fall back to an alternative path only when errno equals ENOSYS. Feature-test macros in the headers are a better guard at compile time, since they stop a program from referring to functions that the target platform never declares.

## Reporting a fallback

When a fallback is taken, log it once at a low verbosity level. A silent fallback makes later performance differences hard to explain, and the log line is the only trace that the preferred path was unavailable.

## Raw system calls versus library wrappers

A C library wrapper hides the raw call number and chooses the right kernel entry point for the running release. Programs that issue system calls directly through a generic syscall interface bypass that choice, so they inherit every missing-call case themselves. On macOS, the vendor does not promise that the raw kernel interface stays stable between releases, so code should call the documented library function and treat ENOSYS from that function as a real signal. Prefer a documented function over a raw number, and when a function is optional, feature-test it at runtime before relying on it.
