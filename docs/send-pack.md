# git send-pack: the sending side of the push protocol, as a standalone command
send-pack is a plumbing command that transmits objects and ref updates to a receiving repository, and it shares its implementation with git push, which is the command most people use for the same job.
Because it bypasses the porcelain layer, it does not update remote-tracking branches and does not run the hooks that git push runs on the client. The sections below describe where it sits in the protocol, the options worth knowing, a dry run example, and the points that differ from a normal push.

## Where it sits
A push has two ends. The sending side, which send-pack implements, computes which objects the receiver lacks and sends them together with the requested ref changes. The receiving side runs its own program to accept the data and update its refs. send-pack talks to that program over whatever transport the URL names, whether a local path, a secure shell connection, or an HTTP endpoint.

Because git push uses the same code path internally, behavior such as atomic updates and thin packs is shared between the two. The difference is the layer above: git push resolves a remote name, consults configuration, updates tracking refs, and runs client-side hooks. send-pack does none of that.

## Options
- --all sends every local branch whose name also exists on the receiver
- --mirror sends all refs and deletes those absent locally, so use it only for backups
- --force allows non-fast-forward updates
- --dry-run reports what would change without sending anything
- --atomic asks the receiver to apply all updates or none
- --thin sends a pack that relies on objects already present on the receiver
- --receive-pack=<command> names the receiving program when it is not the default

## Worked example
Check what a push of one branch would do against a repository reached by a local path, before sending any objects:

```sh
git send-pack --dry-run /srv/git/project.git main:main
```

The output lists the ref that would move and the state it would move from. If the update is a fast-forward and matches expectations, rerun the same command without --dry-run. Pass a refspec in source:destination form for each ref; omitting the destination makes the command assume the names match.

## Differences from git push
git push runs the client-side pre-push hook and send-pack does not. git push also updates the remote-tracking references that show where a remote's branches stand, while send-pack leaves them as they were. Afterward, a git fetch is needed to see the new state through those references.

Authentication is handled by the transport in the same way for both commands, so credentials configured for git push also serve send-pack.

## Mistakes to avoid
- Using --mirror on a shared remote. It deletes any ref the local repository does not have, which can remove other people's work.
- Expecting remote-tracking branches to update after a send. They do not, so a status check based on them will look stale.
- Relying on the pre-push hook to guard a send-pack run. The hook never executes, so checks must be done by hand or on the receiving side.
- Omitting the destination in a refspec and pushing to a branch with an unexpected name.
- Using --force without knowing the receiver's history. A forced update discards the commits it replaces from the branch, though they remain in the object store for a while.

Because send-pack is plumbing, its interface is less stable than the porcelain commands. For scripts, prefer git push, and reserve send-pack for tooling that needs the exact transfer behavior without the client-side policy.
