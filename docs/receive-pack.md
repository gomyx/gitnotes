# The serving end of a push: receive-pack

`git receive-pack` is the program on the receiving side that accepts a push, and you rarely run it yourself because the transport layer starts it automatically whenever a client pushes to that repository.

## Where it runs

When a client pushes over ssh or the git protocol, the serving host runs `receive-pack` in the target repository. It reads the client's list of ref updates, checks each one against the repository's policy, receives the objects needed to make those updates valid, and then moves the refs. The client never writes into the repository directly, so every rule that protects a branch has to be enforced here, on the server side.

A companion program, `upload-pack`, does the matching work for fetches and clones. The two are symmetrical in design, and both can be inspected with the same plumbing commands.

## Options

Two options exist mainly for transport helpers. `--advertise-refs` prints the refs the server would present to a client, without accepting any updates, and it is what a smart HTTP endpoint uses to answer the first request of a push. `--stateless-rpc` makes the command read a single request and exit, which suits protocols where each exchange is a separate connection rather than a long-lived session. Scripts that call the command directly almost always want neither option.

## Settings that guard the receiving repository

Several configuration keys shape what the command will accept. `receive.denyCurrentBranch` controls what happens when a push targets the branch that is checked out in a non-bare repository. The default refuses such a push, because it would leave the working tree out of step with the new tip. `receive.denyNonFastForwards` refuses any update that would discard commits, which is the server-side counterpart of the client's own protection against rewriting history. `receive.denyDeletes` blocks branch and tag deletion, which is useful on repositories that should only accumulate history.

```shell
git config receive.denyNonFastForwards true
git config --get-regexp '^receive\.'
```

Setting the first key on a shared repository protects its branches from accidental force pushes, and the second command lists every receive setting currently in effect so that you can see which defaults you have overridden.

## Hooks it triggers

The command runs hooks at several points. `pre-receive` runs once before any ref changes and can reject the whole push, which makes it the place for policy checks that must apply to all updates together. `update` runs once for each ref and can reject that ref alone, and it receives the old and new object IDs as arguments. `post-receive` and `post-update` run after the refs have moved and are suited to notifications or mirroring, since their exit status cannot undo the push. Because hooks run with the privileges of the server process, keep them short and review them like any other code that executes on the host.

Operators of shared hosts often change a few settings beyond the defaults. `receive.fsckObjects` asks the server to check incoming objects for structural problems before accepting them, which catches malformed pushes at the cost of extra work on each one. `receive.advertisePushOptions` controls whether clients are told that push options are supported. Each setting is independent, so review them together rather than enabling one and assuming the rest follow.

When a push fails on the server with a message about the current branch, check the repository layout first. A bare repository has no checked-out branch and never triggers that refusal, while a repository created with a working tree does. Pushing to a bare copy that clients use as their target avoids the problem, and it is the layout most shared arrangements settle on.
