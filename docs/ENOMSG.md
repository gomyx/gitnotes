# ENOMSG: no queued message matches the requested type

ENOMSG is the errno value reported by a System V message receive when the queue holds no message of the type the caller asked for, and the caller chose not to wait.

## Number and name

On macOS the constant is 91 with the text "No message of desired type". On x86-64 Linux the same name is 42, and the number 91 there is EPROTOTYPE, which means the socket type does not match the protocol. The symbol is defined on both systems, so compare against the name, not the integer, and avoid pasting numbers from one platform into logs of the other.

## When it is returned

msgrcv() selects a message from a queue by its type field. Passing a type value, with the IPC_NOWAIT flag set, returns immediately with ENOMSG when no matching message is present. Without that flag the call blocks until one arrives, so the error only appears in the non-blocking case. A type of zero means the first message of any type, and in that case a non-empty queue never produces this error.

## A common misreading

Programmers often expect this error to mean the queue is empty or broken. It does not. The queue may contain many messages, none of which carry the type that was requested. That situation arises when producers use a type scheme that the consumer did not anticipate, or when a consumer asks for a reply type that was never sent. Printing the types present in the queue is the fastest way to confirm.

## A non-blocking receive in C

The loop below polls for a specific reply type and treats ENOMSG as a normal empty result, so it does not mistake an absent reply for a failure:

```c
#include <errno.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct reply { long mtype; char text[256]; };

int poll_reply(int qid, long want, struct reply *out) {
    if (msgrcv(qid, out, sizeof out->text, want, IPC_NOWAIT) >= 0)
        return 1;
#ifdef ENOMSG
    if (errno == ENOMSG)
        return 0;
#endif
    return -1;
}
```

The function returns 0 for no matching message, 1 when a message was received, and -1 for any real failure.

## Python view

Standard Python does not wrap msgrcv(), so the errno usually arrives through a ctypes binding or a wrapper. Compare the errno attribute of the caught OSError with errno.ENOMSG. Treat the match as an empty poll, the same as in the C version, and let the loop continue or back off.

## Design choice

Prefer a dedicated queue per reply type, or a type scheme that the consumer documents. A consumer that waits for a type nobody sends will poll forever, and a clear protocol makes the empty case rare enough to stand out in a trace.

## Choosing the type argument

The type argument to msgrcv() has three behaviours. A positive value selects the first message of exactly that type. Zero selects the first message of any type. A negative value selects the message with the lowest type that is not greater than the absolute value of the argument. Only the positive case can produce this error with IPC_NOWAIT, because the other two cases match any message in a non-empty queue. Using a negative type lets a consumer drain messages in priority order without knowing every type in advance.

## Draining with a negative type

A consumer that handles several message kinds can ask for a negative type to receive the lowest-numbered kind present, then loop until the call returns ENOMSG. That loop empties the queue in a predictable order without needing to know every type beforehand. Stop the loop on the first ENOMSG, since at that point no message of a type at or below the threshold remains.
