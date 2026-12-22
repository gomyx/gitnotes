# Finding redundant packfiles with pack-redundant

`git pack-redundant` reports packfiles whose every object also exists in other packs, which tells you which of them could be removed without losing anything, though the command itself never deletes a file.

## What counts as redundant

A pack is redundant when the objects it holds are all present in some combination of the other packs in the repository. Reachability plays no part in the test. A pack can be redundant even though some of its objects are no longer referenced by any branch or tag, because the question is only whether the object database would lose data if that pack disappeared. The answer is yes only when no object in the pack exists elsewhere.

Redundant packs typically accumulate after several incremental fetches or pushes, each of which leaves behind a small pack that a later repack has already subsumed. Over time the directory fills with overlapping packs that each contribute little, and that overlap is what this command helps you spot.

## Usage

The synopsis is `git pack-redundant [--verbose] (--all | <pack-filename>...)`. Passing `--all` examines every pack in the local object directory. Naming individual pack files restricts the check to those files, which is useful when you only want to test a pack you are about to delete by hand. `--verbose` adds detail to the report so that you can see which packs were judged to be covered by which others.

The output is a list of pack file paths, one per line. Each path is a candidate for removal, not an instruction to remove it, and the list can change after a repack because the coverage relationships are recalculated from scratch.

## Worked example

Start by looking at how many packs exist and how large they are, then ask the command which ones are covered:

```shell
git count-objects -v
git pack-redundant --all
```

If the second command prints paths, those packs add nothing that the others lack. A common follow-up is to consolidate everything with `git repack -a -d`, which writes one new pack containing all reachable objects and removes the packs it has made obsolete. That approach avoids deleting files by hand and keeps the index files in step with the packs they describe.

## Cautions

Treat the output as advice gathered at one moment. Another process may be writing packs at the same time, and a pack that looked redundant a second ago may have been joined by new objects. Avoid removing pack and index files while a fetch, push, or garbage collection is running in the same repository, since those operations open packs and can fail halfway through.

Also remember that `git pack-redundant` is a diagnostic tool rather than a cleanup routine. Most people never need it, because `git gc` already performs the consolidation that the command would recommend. Reach for it when you want to understand why a repository's object directory is larger than expected, or when you are verifying that a manual repack did what you intended before you discard the old files.

If you script the check, capture its output into a file and review it before any deletion step. The pack names it prints are paths inside the object directory, so a script that removes them should resolve them relative to that directory and never accept arbitrary input. Keep the list together with the date you ran the check, because the object directory can change between the check and the action. After consolidating, run `git fsck` to confirm that the remaining packs still describe every reachable object, and compare `git count-objects -v` with the figures you recorded before you began.
