# EIDRM: a System V IPC object was removed while a process was using it

EIDRM is the errno value returned when a message queue, semaphore set, or shared memory segment a process refers to has been removed by another process or by an administrator.

## Number and name

macOS defines EIDRM as 90 with the text "Identifier removed". On x86-64 Linux the name is still in use with the value 43, and the number 90 there is EMSGSIZE, which concerns a message that is too large for its socket. Because the symbol is common to both systems the code can use it directly, but any integer copied from one platform's output is meaningless on the other.

## Which calls report it

The System V interfaces return this value from msgsnd(), msgrcv(), semop(), semctl(), and shmat() when the identifier they were handed no longer names a live object. The identifier is an integer key or ID handed out by msgget(), semget(), or shmget(). Once the object is removed, that ID is invalid, even if another object later reuses the same number.

## Typical causes

- A cleanup script or an administrator removed the queue while a long-running consumer still held its ID.
- A process removed its own object during shutdown and then another process continued to write to it.
- A stale ID was saved to a file and reused after a reboot or after the object was recreated.

## Inspecting and cleaning up

The ipcs command lists the System V objects present on the machine, and ipcrm removes one by its ID. Listing before removing shows whether the object still exists, which helps separate a race from a stale reference:

```sh
#!/bin/sh
ipcs -q
ipcs -s
ipcs -m
# ipcrm -q <msqid>   # remove a queue only after confirming it is orphaned
```

## Handling it in Python

Python can reach these calls through ctypes or a third-party wrapper. When the call fails, compare the errno attribute of the OSError with getattr(errno, "EIDRM", None). Treat the value as a reason to look up the object again. A new ID must be obtained from the get function before the operation is retried, because retrying with the old ID cannot succeed.

## Handling it in C

In C, check the return of msgsnd() or msgrcv(). On a match with EIDRM, close the local state and call the matching get function to obtain a new identifier. Guard the symbol with #ifdef EIDRM only if the code must build on unusual platforms, since the name is defined on both macOS and Linux.

## Design note

Create a message queue with an owner that is responsible for removing it, and have consumers handle the error as a normal shutdown signal. Two processes that both believe they own the object are the usual source of the race.

## Keys, identifiers, and reuse

A System V object has a key chosen by the creator and an identifier returned by the get call. A key can be derived from a path with ftok(), and the private key value creates a new object every time. Identifiers can be reused after removal, so a stale identifier may later refer to a different object. Storing the key rather than the identifier and looking the identifier up at startup avoids most reuse surprises, though the key can also collide with an unrelated object.

## Recovering a removed queue

A consumer that sees this error should not spin on the old identifier. The recovery path is to close any local state, look up the key again with the get call, and create the object if the lookup fails because it no longer exists. Coordinate the recreation through the owner, because two consumers that each create a fresh queue end up with two queues and split the messages between them.
