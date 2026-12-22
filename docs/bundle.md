# Moving history with git bundle

`git bundle` packs references and their objects into one file that another repository can clone or fetch from. It suits transfers where no network path exists between machines, such as sneakernet to a restricted lab or a backup stored offline.

## The four subcommands

`create` writes a bundle from revision arguments. `verify` checks that a bundle is complete enough to use in the current repository. `list-heads` prints the references a bundle contains, and `unbundle` extracts objects and refs into the repository without checking anything out. Each takes a file path, and `list-heads` and `unbundle` also accept ref names to narrow the result.

## Creating a full bundle

A bundle of everything in a repository includes every branch, tag, and object reachable from them:

```sh
git bundle create /media/transfer/widgetkit.bundle --all
git bundle verify /media/transfer/widgetkit.bundle
```

`verify` reads the file header and confirms that the objects it depends on are present. A full bundle has no dependencies, so verification passes on any machine running a compatible Git version. The result can be cloned directly, which makes the bundle a complete substitute for a remote for that one transfer.

## Creating an incremental bundle

To send only the new work, name the revisions you want and exclude the ones the receiver already has with a caret. The receiver must hold the excluded commits, or the bundle cannot be applied:

Naming `main` and excluding `v2.3.0` with a caret produces `delta.bundle`, whose only prerequisite is that tag.

The excluded tag becomes a prerequisite recorded inside the bundle. When the receiver runs `verify` against the wrong base, the command reports which prerequisites are missing, which is the earliest and cheapest place to catch the mismatch.

## Receiving

Fetching from a bundle works like fetching from a remote. Point `git fetch` at the file and name the refs you want, or clone from it for a fresh copy. `unbundle` writes objects into the object store without updating refs, which is useful when you want to inspect the data before deciding how to integrate it.

## Checking contents before fetching

`git bundle list-heads` shows which references a file carries, and it accepts ref names so you can confirm that one branch is present. Run it on the receiving side as a second check that the transfer delivered what the sender intended. For an incremental bundle, the prerequisite commits named in its header are the ones the receiver must already hold before fetching.

## Size and compression

Bundles store packed objects, so a full bundle is close in size to what a fresh clone would transfer. Compare the file sizes of a full and an incremental bundle to judge whether the incremental form is worth the extra bookkeeping. For very large histories, a chain of incremental bundles, each based on the previous one, makes each step easier to verify and to retry.

## Mistakes to avoid

Do not skip `verify` before deleting the source. A bundle that was truncated during copying can look normal until you try to use it, and verification catches that case early.

Do not assume an incremental bundle can be applied anywhere. It works only where its prerequisites exist, and a receiver that has rewritten history will fail the check.

Do not forget that `--all` includes tags and remote-tracking references as well as local branches. That is usually what you want for a backup, but it can surprise someone expecting a lean transfer.

Do not treat a bundle as a live mirror. It is a snapshot of refs at the moment of creation, and it does not follow later changes in the source.
