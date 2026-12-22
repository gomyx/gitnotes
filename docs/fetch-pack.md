# git fetch-pack: the low-level client that negotiates a pack

`git fetch-pack` is the plumbing command that performs the client side of the fetch protocol: it talks to a remote, works out which objects are missing, and receives them as a pack file, but it does not update any refs on its own.

## Where it sits in a fetch

When you run the porcelain `git fetch`, the work is divided among several layers. The porcelain decides which refspecs to request and how to update tracking refs. The transport layer opens a connection, and the negotiation logic exchanges lists of commits each side already has. `fetch-pack` is the piece that drives that negotiation and then receives the pack that results. Users almost never call it directly, because the porcelain wraps all of these steps together with the bookkeeping they need.

The command is useful in two situations: when you are debugging a transport problem and want to see the protocol exchange in isolation, and when you are writing tooling that needs the pack without the side effects of a normal fetch. Because it leaves refs alone, nothing in your repository's naming changes as a result of running it.

## Options and arguments

The command takes a repository location and a list of refs to request. The `--all` option asks for every advertised ref, and `--stdin` reads the list of refs from standard input, which suits scripts that compute their own selections. `--quiet` suppresses the progress output that normally appears on standard error.

`--keep` tells the command to leave the received pack in the object store as a kept pack rather than exploding it into loose objects, which is the form a caller usually wants when the transfer is large. `--thin` allows the sender to use deltas against objects the receiver already has, reducing transfer size. `--depth=<n>` requests a shallow transfer limited to a number of commits, matching the behaviour of the porcelain option of the same name.

The command prints the object name it received for each requested ref, one per line. A script can read that output to learn what the remote pointed to at the moment of the request, without consulting the tracking refs.

## Worked example

```
$ git fetch-pack --all --keep --quiet ../upstream.git
```

This asks a local repository at `../upstream.git` for all of its refs, keeps the received pack intact, and prints nothing extra. Afterwards the new objects exist in the local object store, but no branch or tracking ref has changed. A follow-up command would have to point a ref at one of the received commits explicitly, which is the job the porcelain normally does.

If the same request were made with `git fetch`, the tracking refs would move and the transfer would be recorded in `FETCH_HEAD`. The lack of those side effects is the reason to choose the lower-level command.

## Mistakes to avoid

Expecting new commits to appear on a branch after running the command is the most common error. The objects are present but unreferenced, and they will be pruned by garbage collection if nothing points at them.

Passing a refspec in the form used by the porcelain command does not work here, because this command takes plain ref names. Confusing the two formats leads to a request for nothing.

Running the command against a transport that is not reachable produces protocol errors that can look like corruption. Confirm connectivity with `git ls-remote` first, since that command uses the same advertisement step and is much easier to read.

Finally, do not rely on this command for routine work. The porcelain `git fetch` handles refs, pruning, tags, and submodules correctly, and those concerns are exactly what the low-level command leaves to the caller.
