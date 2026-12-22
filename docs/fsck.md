# git fsck: verifying the connectivity and integrity of the object database

`git fsck` checks that every object in the repository is well formed and that the objects reachable from refs form a complete graph, and it reports anything missing, corrupt, or unreachable.

## What it checks

By default the command walks the graph starting from every ref and from the reflogs. It confirms that each commit, tree, tag, and blob it reaches exists and that its contents parse correctly. Missing objects are reported as broken links, and objects whose stored hash does not match their contents are reported as corrupt. Objects that exist but are not reachable from any ref are listed as dangling, which is normal after a rebase or a reset and is usually harmless.

The `--full` option widens the search to include objects in alternate object stores and packs that are not linked from refs, which makes it slower but more thorough. `--strict` enables extra checks on object format, such as rejecting malformed author lines, which helps when history came from an unusual source.

## Options that change output

`--unreachable` prints objects that no ref points to, and `--no-dangling` hides the dangling list when you only want errors. `--root` lists root commits, which is useful when reviewing a history that was grafted or imported. `--tags` reports tag objects that are not reachable, a case that often follows deleting a tag without its object.

`--connectivity-only` skips the content checks and verifies only that the graph is complete, which is a faster test when the question is about missing objects. `--name-objects` labels each object with a path-like name derived from the reference that reaches it, which makes the report easier to act on.

`--lost-found` writes dangling commits and blobs into directories under `.git`, one for commits and one for other objects. This option changes the repository's directory layout by creating those folders, so use it only when you intend to inspect the recovered objects.

## Worked example

```
$ git fsck --connectivity-only --name-objects
Checking connectivity: 48213, done.
dangling commit 3f9a2c1 (refs/stash)
```

The run completed the connectivity walk over 48,213 objects without finding a missing link, and it reports one dangling commit that a stash once referenced. A dangling commit like this is a candidate for recovery if the stash was dropped by mistake. The output contains no errors, so the graph is intact.

If the walk had reported a `missing blob` line, the next step would be to locate a copy of the object from another clone or a backup, because the command cannot reconstruct content on its own.

## Mistakes to avoid

Treating every dangling object as a problem causes needless worry. Dangling objects are the normal leftovers of rewriting history, and they disappear once garbage collection runs after the grace period.

Running the command with `--lost-found` on a repository you are actively using can create clutter in the `.git` directory. Clean up the recovery folders afterwards.

Expecting the command to repair damage is wrong. It diagnoses problems and can recover some dangling objects, but it does not rebuild missing ones. Restore from a remote or backup in that case.

Finally, a clean result from a quick connectivity check does not prove every stored object is sound. For a stronger guarantee, run a full check, which verifies content hashes across the whole store.
