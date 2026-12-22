# git update-index

update-index edits the staging index directly, adding, removing, or re-describing entries without going through the porcelain commands. That makes it the tool for scripted or unusual index changes.

## What the index holds

The index is a sorted list of entries. Each entry records a path, a file mode, an object id, and cached stat data that lets git decide quickly whether a file changed. The mode matters for executable bits, and the stat data is what lets status run quickly on large trees. update-index works on this list and nothing else. It creates no commits and touches the working tree only when a flag asks it to.

## Flags

--add allows new paths to enter the index, and --remove drops a path whose file is missing from the working tree. --force-remove removes an entry even when the file still exists. --refresh rereads the stat data for every entry and reports paths whose contents changed, which is how git repairs a stale index after an external tool rewrote files. --really-refresh does the same while ignoring some cached information.

--cacheinfo sets an entry from three values written as mode,object,path, which stages content that exists only as an object and has no file on disk. --chmod=+x or --chmod=-x changes the executable bit of a tracked file without editing its content. --index-info reads many such records from standard input in one pass, far faster than repeated calls.

--assume-unchanged and --skip-worktree tell git to stop checking a path, which suits very large generated files and sparse checkouts respectively. Both hide real changes from status and must be used with care.

## Executable bit in practice

Mark a script as executable in the index so the mode is recorded for every clone, then confirm the result:

```sh
git update-index --chmod=+x scripts/deploy.sh
git ls-files --stage scripts/deploy.sh
```

The listing shows the mode column reading 100755, which is what a fresh clone receives.

## Bulk updates

--index-info accepts lines in the format that ls-files --stage prints, so a generator can produce the whole list once and apply it in a single pass. That avoids paying the lock and write cost for each path. Verify the result with git ls-files --stage afterwards.

## Hazards in scripts

--assume-unchanged makes it easy to hide a real modification from yourself. A file marked this way keeps its stale state in status and can be overwritten by a later checkout without warning, so note every path you mark and clear the flag when finished.

If another git command is running, an index update can fail with a lock error. Wait for the other process to finish rather than deleting index.lock, which risks a corrupt index if that process is still writing.

--cacheinfo does not check that the object exists. A typo in the object id creates an entry git cannot read, and the error appears only later, at commit or checkout time.

## Reading the stage numbers

During a conflicted merge, entries carry stage numbers 1, 2, and 3 for the common ancestor, ours, and theirs copies. ls-files --stage prints them, and update-index can resolve the conflict by writing a stage-zero entry for the path. Editing stage numbers by hand is rarely wise, because a stage-zero entry tells git the conflict is finished, whether or not the content is right.

## Working tree interaction

Among the flags here, only --refresh reads the working tree to compare stat data. A flag such as --add with a path reads the file to hash it, so the stored content is whatever the file held at that instant.
