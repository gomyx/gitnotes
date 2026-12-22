# EPROGUNAVAIL: the server does not export the requested program

EPROGUNAVAIL is the errno value for an RPC reply saying that the server has no program registered under the program number the client asked for, so nothing is listening for that service.

## Values on each platform

On macOS the constant is 74 and its description reads "RPC prog. not avail". On x86-64 Linux the number 74 is EBADMSG, a name for a corrupted message, and the glibc headers do not define EPROGUNAVAIL. Any portable program has to treat the symbol as optional. Test for it with a preprocessor guard in C, or with getattr in Python.

## What produces it

The client library receives a reply with a program-unavailable status and converts it into this errno. The usual sources are the mount daemon, the NFS server daemon, and the portmapper or rpcbind service that maps a program number to a port. A single tool call can contact several of them in turn, so the failing one is not always the one named in the command.

## Typical causes

- The daemon is not running. A host that never exported a share may simply not run the mount service at all.
- The server has no export for the requested path, so the mount daemon has nothing to serve.
- A firewall or a stale rpcbind registration hides a service that is actually up.
- The client asked for a program number from a protocol the server never implemented.

## Diagnosis from the shell

Ask the server what it has registered before changing the client. The rpcinfo command lists program numbers, versions, and transports known to a host, and showmount reports the exports a mount daemon publishes:

```sh
#!/bin/sh
host="$1"
rpcinfo -p "$host" || exit 1
showmount -e "$host"
```

If the program is missing from the rpcinfo output, the fault is on the server side. If it is present but showmount shows nothing, check the export file on the server.

## Handling it in Python

The errno module defines EPROGUNAVAIL only where the platform headers provide it, so look it up with getattr. Catch OSError, compare the errno attribute, and report which host and service failed. Do not retry in a tight loop, because the condition persists until someone starts the daemon or adds the export.

## Handling it in C

The C version is the same check against the header symbol, placed inside an #ifdef block. Log the program number with the host name, because the number is the only identifier the server gave you.

## Program numbers in practice

ONC RPC identifies a service by a 32-bit program number, and the portmapper on port 111 maps that number to a transport endpoint. The portmapper itself is program 100000. The mount protocol uses 100005 and the NFS protocol uses 100003. A client that asks the portmapper for a number and receives no mapping will normally stop there, so a program-unavailable reply during an NFS mount usually means the mount daemon was never registered. Checking the portmapper first separates a missing registration from a service that is registered but silent.

## Retry policy

Because a missing registration persists until an administrator acts, a retry loop with a fixed delay mostly adds noise. A better policy is to make one attempt, report the host and program number, and let the caller decide whether to wait. If a tool must wait for a daemon to come up at boot, poll the portmapper for the program number at a modest interval and stop after a fixed total time, so a permanent misconfiguration fails in bounded time.
