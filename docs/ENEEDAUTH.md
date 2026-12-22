# ENEEDAUTH: the peer wants a credential the request did not carry

ENEEDAUTH is the errno value for a reply telling the caller that the remote side requires an authenticator of some kind, but the request went out without one.

## Values by platform

macOS defines ENEEDAUTH as 81 with the text "Need authenticator". On x86-64 Linux the number 81 is ELIBSCN, a shared library section error, and glibc defines no ENEEDAUTH symbol. Consequently a number taken from a macOS trace means nothing on Linux. Keep the symbol in code, guarded by a preprocessor test, so the file still compiles elsewhere.

## Difference from its neighbour

This error is related to EAUTH but answers a different question. EAUTH says the credentials that were sent failed verification. ENEEDAUTH says no usable credentials were sent at all, because the request used the null authentication flavour while the server expects one that carries identity. The fix is to add an authenticator to the request, not to change one that is already present.

## Where it appears

It comes from the RPC layer, where each call carries an authentication flavour in its header. A server that refuses an unauthenticated call replies with a status that the client library converts to this errno. Network file protocols are the main place to see it, because they often require a credential even for read operations on an exported path.

## A C check before calling

The sketch below shows the shape of a retry that adds credentials only when the first reply asks for them. The real call and credential constructors depend on the library in use, so the placeholders are marked:

```c
#include <errno.h>
#include <stdio.h>

int call_with_auth(void *cl, int (*send_plain)(void *),
                   int (*send_authed)(void *)) {
    if (send_plain(cl) == 0)
        return 0;
#ifdef ENEEDAUTH
    if (errno == ENEEDAUTH) {
        fprintf(stderr, "server requires credentials; retrying\n");
        return send_authed(cl);
    }
#endif
    return -1;
}
```

## Handling it in Python

Python code can compare exc.errno against getattr(errno, "ENEEDAUTH", None). Because the value is missing on some platforms, check for None before using it. A good practice is to build the authenticated request once, reuse it for the session, and attach it up front when the export is known to require it. That avoids a round trip for every call.

## Logging

When a retry with credentials succeeds, note which flavour was accepted. The next time the same host is contacted, that flavour can be configured directly, and the extra round trip disappears.

## Authentication flavours

ONC RPC names its authentication flavours with small integers. The null flavour is 0, the system flavour that sends a user and group identity is 1, Diffie-Hellman authentication is 3, and the GSS-based flavour is 6. A server that rejects the null flavour with this error expects one of the others. Choosing a flavour is a property of the mount or the service configuration, so the client-side fix is to select the flavour the server lists, not to guess one.

## Choosing a flavour in configuration

Where a mount or service accepts a security option, the value names the flavour the client should send for every call. Setting it explicitly avoids the extra round trip that the reactive retry costs, and it makes the expected identity visible in configuration review. Record the chosen flavour next to the export it applies to, because a server that changes its export rules will reject a flavour that worked yesterday with the same error.
