# git filter-branch: rewriting history with shell filters

`git filter-branch` rewrites the commits on a set of refs by running shell commands against each commit's tree, index, message, or environment, and it is the older built-in mechanism for bulk history edits.

## Status and caveats

The command is documented as deprecated, and its own manual warns that it is slow and easy to misuse. Recent Git releases still ship it, but new work is better done with a separately maintained rewriting tool. Read the warning that the command prints when it starts, because it reflects real hazards such as leaving old objects reachable through backup refs.

Because every commit in the range is rebuilt, the operation changes every hash from the first affected commit onward. Anyone who has cloned the repository will need to fetch the rewritten history and reset to it, and any open pull requests against the old commits will be disturbed.

## Filters and what they receive

Each filter runs once per commit. `--tree-filter` runs a command in a checked-out copy of the commit's tree, so it can edit files directly, but it is slow because every commit is checked out. `--index-filter` runs against the index only, without checking out files, which is much faster and suits removing files from history. `--msg-filter` reads the old message on standard input and writes a new one. `--env-filter` lets you alter the author or committer variables. `--commit-filter` replaces the commit step itself and is rarely needed.

`--subdirectory-filter` keeps only one directory and promotes its contents to the root. `--prune-empty` drops commits that become empty after filtering. `--tag-name-filter` rewrites tag names as they are carried over.

The command backs up the original refs under `refs/original/`. Refusing to overwrite an existing backup is deliberate, so a second run requires `-f` or `--force` after you have decided that the old backup can go.

## Worked example

```
$ git filter-branch --prune-empty --index-filter \
    'git rm --cached --ignore-unmatch secrets.env' -- --all
```

The index filter removes `secrets.env` from every commit on every ref. `--ignore-unmatch` keeps the command from failing on commits where the file never existed. `--prune-empty` removes any commit that ends up with no changes, and `--all` is the revision argument that selects every ref. After the run, the original refs remain under `refs/original/` until you delete them.

Verify the result with `git log --all -- secrets.env`, which should print nothing, before you expire reflogs and garbage-collect the backups.

## Checking the result

After a rewrite, compare the old and new histories before deleting anything. Counting commits with `git rev-list --count` on each side shows whether `--prune-empty` removed only the commits you expected. Spot-checking a few commits with `git log --stat` confirms that file contents match. Leave `refs/original/` in place until those checks pass, because while the backups exist the old refs can be pointed back at with `git update-ref`.

## Mistakes to avoid

Running a tree filter on a large repository without expecting a long wait is a common error. Index filters are the better choice whenever the change does not need the file contents.

Forgetting the backup refs leaves the old objects in the repository. Delete `refs/original/`, expire the reflog, and run `git gc` when you want the data truly gone.

Running the command with a dirty working tree fails, because the rewrite needs a clean state. Commit or stash changes first.

Finally, do not assume an edit to a commit message will update tags or notes. Tags need `--tag-name-filter`, and notes and reflogs need their own handling, so check every reference type after the run.
