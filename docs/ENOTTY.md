# ENOTTY: Inappropriate ioctl for device (errno 25)

ENOTTY is returned when an `ioctl` request is issued to a file that does not support it, most often because the request is terminal-specific and the file is a regular file, a pipe, or a socket.

## Why the name is misleading

The name suggests a teletype, and historically it was one. The kernel returns it for any file descriptor whose driver does not implement the requested control code. Terminal calls such as `TCGETS`, which reads the terminal's line settings, and `TIOCGWINSZ`, which reads the window size, fail this way on anything that is not a terminal. Modern uses include a pipe, a regular file, a socket, or a device that has no control interface for that request.

The error is therefore a question about capability, not about the object's identity. A descriptor can be perfectly healthy and still return ENOTTY for a particular call. Several C library functions depend on this. `isatty(3)` is implemented with a terminal ioctl, and it returns 0 with errno set to ENOTTY when the descriptor is not a terminal. Programs that check `isatty` before choosing output behaviour should not treat the errno as a failure.

On macOS and the BSDs the number and text are the same, and the terminal ioctl set is nearly identical, so the same logic applies.

## When it indicates a real problem

Most ENOTTY reports come from code that asked for terminal information on a non-terminal. The unexpected cases are the ones that matter: a tool that expects to draw a progress bar and crashes when its output is redirected to a file, or a library that reads the window width on a pipe and gets ENOTTY where it expected a number. Both are bugs in the caller, and the fix is to test before asking.

Shell tools show the same behaviour. `stty` on a redirected standard input prints an error about inappropriate ioctl, which is the message users see most often. The command is working as intended; it simply has no terminal to configure.

## Testing before the call

The portable way to ask whether a descriptor is a terminal is `isatty`. Use it to choose behaviour, and fall back to plain output when it returns false.

```c
#include <stdio.h>
#include <sys/ioctl.h>
#include <unistd.h>

int terminal_width(int fd, int fallback)
{
    struct winsize ws;
    if (!isatty(fd))
        return fallback;          /* pipe, file, or socket */
    if (ioctl(fd, TIOCGWINSZ, &ws) != 0)
        return fallback;          /* terminal but size unknown */
    return ws.ws_col;
}

int main(void)
{
    printf("columns: %d\n", terminal_width(STDOUT_FILENO, 80));
    return 0;
}
```

Checking `isatty` first avoids the errno entirely, and the second check covers the rarer case of a terminal that does not report its size.

## Shell habits that avoid the message

Redirecting output is the most common trigger. A script that calls `stty` or uses `tput` should guard the call with `[ -t 0 ]` or `[ -t 1 ]`, which tests whether standard input or standard output is a terminal, and skip the call otherwise. Scripts that print colour codes can check the same test so that logs written to a file do not fill with escape sequences.

## Reading an ENOTTY in a log

An ENOTTY in an automated job almost always means the job was started without a terminal, such as from a cron entry, a container, or a CI runner. The tool that reported it probably did not need the terminal and was calling for information out of habit. Find the call that issued the ioctl, which `strace -e ioctl` shows on Linux, and decide whether it belongs at all.

## Where it differs from its neighbours

ENOTTY is about whether the file supports a control request. EINVAL means the request is supported but an argument is wrong, and ENODEV means the device driver is absent or does not handle the operation. Keeping those three apart makes it clear whether the fix is in the caller's choice of file, its arguments, or the hardware setup.
