# EBADRPC: a remote call message that fails to decode

EBADRPC is the errno value that signals a remote procedure call message could not be decoded, usually because the bytes on the wire did not match the XDR layout the receiver expected.

## Where the value comes from

On macOS the constant is defined in the system errno header with the number 72 and the description "RPC struct is bad". Linux does not follow that numbering. The glibc headers define no EBADRPC symbol at all, and on x86-64 Linux the number 72 is EMULTIHOP, which refers to multihop links. Code that names the constant therefore has to guard the reference, because a bare use will not compile against Linux headers.

## Calls that report it

An ordinary read or write on a socket does not normally produce EBADRPC. The value comes out of the RPC layer in libc, the code behind clnt_call() and its relatives, and from NFS mount helpers that reach the mount daemon through RPC. When a command-line tool shows this error, the tool is almost always making RPC calls internally, so the useful question is which procedure was in flight when the reply failed to decode.

## Typical causes

- The client and the server disagree about a procedure's argument layout, often after only one side was upgraded.
- A request is larger than the path MTU, so a UDP datagram arrives truncated and the decoder runs out of bytes.
- A middlebox or an unreliable path alters bytes in transit.
- A hand-built payload leaves out XDR padding. XDR rounds opaque data and strings up to a four byte boundary, and a missing pad shifts every field after it.

## Handling it in C

Check the return status of the call first. Look at errno only in the one case you care about, and guard the symbol so the code still builds on Linux:

```c
#include <errno.h>
#include <rpc/rpc.h>
#include <stdio.h>

enum clnt_stat st = clnt_call(cl, PROC_READ, xdr_args, &args,
                              xdr_result, &result, timeout);
if (st != RPC_SUCCESS) {
    fprintf(stderr, "rpc failed: %s\n", clnt_sperrno(st));
#ifdef EBADRPC
    if (errno == EBADRPC)
        fprintf(stderr, "reply did not decode; check struct versions\n");
#endif
}
```

The enum that clnt_call() returns is a separate type from errno. A reply that fails to decode can set errno to EBADRPC while the status comes back as a generic failure, so print both when you diagnose.

## Handling it in Python

The errno module exposes EBADRPC only on builds whose headers define it. Reading errno.EBADRPC directly raises AttributeError on Linux, so fetch it with getattr and a default of None. Catch OSError, read its errno attribute, and compare the number. Do not compare message text, since the wording can change between releases.

## Recovery

A decode failure is deterministic. Retrying identical bytes usually fails the same way, so retry only after you have ruled out a transient network fault. Log the procedure number, the program version, and the size of the payload, then correct the mismatch on whichever side is out of date.

## Reading the XDR layout

XDR, the encoding used under most of these calls, stores every integer as four bytes in big-endian order. Strings and variable-length opaque data carry a length word followed by the bytes, padded with zeros to the next four byte boundary. Fixed-length arrays have no length word, and unions begin with a discriminant that selects which arm follows. When a decoder reads a discriminant it does not recognise, or a length that runs past the end of the datagram, it stops and reports this error. Comparing the expected layout against a packet capture is the most direct way to find the field where the two sides diverge.
