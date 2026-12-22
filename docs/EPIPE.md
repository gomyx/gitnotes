# EPIPE (Broken pipe, errno 32)

A write fails with EPIPE once every reader of the pipe or socket has closed its end, leaving the writer holding data nobody will read.

## Numeric value and symbol

EPIPE is 32 on Linux, macOS, and the BSD family. The number is stable across those systems, but C code should compare the symbolic name from the errno header and Python code should use errno.EPIPE, so the comparison survives any future renumbering.

## Which calls produce it

write(2), writev(2), send(2), and sendmsg(2) can all fail with EPIPE. Stdio functions such as fwrite and fflush pass the same failure upward, so errno is usually still EPIPE when they return. The kernel checks for a live reader before it copies anything. When none exists, it raises SIGPIPE on the writing thread. If that signal is ignored or blocked, or a handler returns, the system call fails with EPIPE. Because the default disposition of SIGPIPE terminates the process, a program that never changes it may die before it can read errno at all.

Errno is only meaningful after a call reports failure. Check the return value first, then read errno. A successful write can leave a stale value behind.

## Typical causes

The most common trigger is a pipeline stage that exits early, as in `yes | head -n 1`. The producer keeps writing, the consumer is gone, and the next write fails. A child process that crashes while its parent still holds buffered data for the child's stdin produces the same result. On a TCP connection, the first write after the peer sends FIN often succeeds, because the local kernel cannot know the peer has stopped reading. A later write typically fails with EPIPE, though ECONNRESET sometimes arrives first if the peer sent a reset.

Long-running loggers hit this when they keep writing to a descriptor whose reader was restarted under them. The fix there is to reopen the destination, not to retry the same write.

## Handling it in C

Install SIG_IGN for SIGPIPE once at startup, preferably with sigaction, so every broken write returns -1 and the program can decide what to do. Sockets also offer per-call control: pass MSG_NOSIGNAL to send on Linux, or set SO_NOSIGPIPE on the socket on macOS.

```c
struct sigaction sa = {0};
sa.sa_handler = SIG_IGN;
sigaction(SIGPIPE, &sa, NULL);

ssize_t n = write(fd, buf, len);
if (n < 0 && errno == EPIPE) {
    close(fd);   /* reader is gone: stop producing output */
    return 1;
}
```

## Handling it in Python

CPython sets SIGPIPE to ignored during startup, so a broken write raises BrokenPipeError. That class derives from ConnectionError and OSError, and its errno attribute is errno.EPIPE. Command-line filters that print to stdout often want the traditional behaviour instead, so they set signal.signal(signal.SIGPIPE, signal.SIG_DFL) at the top of main and let the process end quietly.

Scripts that catch the error should redirect standard output to os.devnull before exiting. The final flush of sys.stdout runs during interpreter shutdown, and a second BrokenPipeError there prints a noisy traceback that the first catch was meant to prevent.

## Watching it happen

On Linux, strace shows the sequence directly. A write that fails reports -1 with EPIPE, and a line just before it shows SIGPIPE being delivered when the default disposition applies. Running the program under strace with write and signal filters keeps the output short. Shells keep per-stage exit codes as well: bash stores them in PIPESTATUS, and zsh uses the lowercase pipestatus array. A stage that died from a signal reports a status above 128, which tells you the consumer was killed rather than finishing normally. That difference matters when deciding whether the writer should count the run as a success.

Losing data silently is the other hazard. When the reader leaves early by design, as head does, discarding the remaining output is the intended behaviour. When the reader crashed, the writer should record how many bytes it managed to send, so a retry can resume from the right offset.
