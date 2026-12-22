# Clearing loose duplicates with prune-packed

`git prune-packed` removes loose object files that already exist inside a packfile, reclaiming disk space without changing which objects the repository can reach.

## Why duplicates appear

A loose object is written as an individual file under `.git/objects`, while a packed object lives in a `.pack` file alongside its index. The two forms coexist after a fetch that brings in objects which were also in a pack, after an explicit pack operation that did not remove the loose originals, or after a repository was copied in a way that duplicated its contents. Git reads either form correctly, so the duplicates are harmless except for the disk space and the clutter they add to the object directory.

Because the content is identical, deleting the loose copy never loses data while a matching object is still present in a pack. That guarantee is the reason the command can work without asking for confirmation.

## Flags

The command accepts `-n` or `--dry-run`, which lists the loose files it would delete without removing them. `-q` or `--quiet` suppresses the normal progress output, which is useful inside scripts that only care about the exit status. Those two options cover the everyday uses, and the command takes no arguments naming specific objects, since it always considers the whole object directory.

## Worked example

Run the dry form first so that you can see how many files are affected, then run the command for real if the number looks reasonable:

```shell
git prune-packed --dry-run
git prune-packed
```

Neither invocation changes the packs themselves. The pack and index files remain exactly as they were, and only the redundant loose files are removed, so a subsequent `git fsck` should report the same state as before the cleanup.

## Relation to repack

`git repack -d` performs this step as part of its work, after it has written a new pack and removed any packs the new one made redundant. For that reason, a repack with the `-d` option usually leaves nothing for `prune-packed` to do. Running the command separately is most useful after an operation that wrote packs without the `-d` option, or after a transfer that left loose copies beside the packed versions.

If you find that loose duplicates keep returning, look at the process that creates them rather than repeatedly cleaning up after it. A scheduled repack with `-d`, or a periodic `git gc`, will keep the object directory tidy without requiring you to remember this command at all.

Because the command removes only redundant copies, its effect on disk usage can be modest on a repository that was packed carefully in the first place. The most noticeable gain comes from repositories copied between machines by hand, or ones that received many small fetches over a long period without repacking. Measure before and after with `git count-objects -v`, comparing the loose object count and the size figure in kilobytes. The packed figures should barely change.

Permissions matter when the command runs under a different account than the one that created the repository. Removing a file requires write permission on its directory, so a run under a user without that permission reports failures for some files and succeeds for others. The result is a partly cleaned object directory, which is harmless but confusing. Run the command as the owner of the repository, or fix ownership first, and then recheck the count. Also run it while no fetch, push, or commit is writing into the same repository, so that the object directory does not change under the command.
