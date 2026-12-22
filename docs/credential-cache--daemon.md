# git credential-cache--daemon: the background process behind the cache

The credential-cache--daemon program is an internal helper that the credential-cache helper starts in the background, and it holds credentials in memory on behalf of Git commands that need them.

## Who starts it

Users do not run this program directly. The credential-cache helper launches it the first time a credential needs to be stored and no daemon is listening on the socket. The launch happens detached from the terminal, so the daemon keeps running after the command that caused it has finished. Its name uses a double hyphen to signal that it belongs to the implementation rather than to the public interface, and the exact arguments it accepts may change between releases of git.

## Arguments it accepts

The program takes an optional timeout, given in seconds, and the path of the socket it should listen on. The parent helper constructs both values from its own options, so the timeout you set in the credential helper configuration is the one that reaches the daemon. Passing a different socket path directly to the daemon will create a listener that the helper cannot find, which is one of the more confusing ways to lose a cache.

## Lifetime and expiry

The daemon keeps each entry until its timeout passes, measured from the moment the entry was stored or last used. When every entry has expired, the process has nothing left to serve and it exits on its own. Because the entries live only in memory, a daemon that is killed takes its contents with it, and the next Git command simply prompts for the password again. Nothing about this lifetime is written to disk, which means there is no file to inspect when you want to know why a prompt appeared.

## Diagnosing a daemon that will not go away

If a process lingers after you expected it to exit, list the processes whose command line mentions the daemon. The output shows its process identifier and its socket path, which tells you which configuration started it. Stopping it through the helper's exit action is cleaner than sending a signal, because the helper removes the socket file as part of that action. A socket file that remains with no process behind it can be deleted safely, and the next run will create a fresh one.

```sh
ps -ax -o pid,command | grep 'credential-cache--daemon' | grep -v grep
```

## Interaction with several accounts

Each distinct socket path produces its own daemon, so two accounts on the same machine can keep separate caches if they use separate sockets. Sharing a single socket between accounts is possible but mixes their entries, and the daemon will then serve a credential to whichever command asks for that host and path first. Keeping sockets separate avoids that confusion.

## What to do instead of calling it

If you need to clear the cache, use the helper's exit action rather than the daemon. If you need a longer lifetime, change the timeout in the helper configuration rather than in the daemon arguments. Reading the source of the daemon is useful for learning how the protocol works, but relying on its internal behaviour in scripts ties your automation to details the project does not promise to keep stable.

A daemon keeps the environment it was started with, so variables exported later in another shell do not reach it. If a proxy setting or a helper path changes, stop the daemon through the helper's exit action and let the next command start a fresh one. Restarting the shell alone does not reset it.
