# git count-objects: measuring loose objects and packs

Git count-objects reports how many objects sit loose in the object store, how much disk space they occupy, and how many packfiles exist, which tells you whether a repository is due for repacking.

## Default output

Run with no options, the command prints two numbers. The first is the count of loose objects, and the second is the disk usage of those objects in kibibytes. Loose objects are the individual compressed files that git writes for each new blob, tree, or commit before any repacking happens. A repository that has just been cloned usually shows a small count, while one that has been committed to heavily without maintenance can accumulate thousands. The default output says nothing about packed objects, which is why the verbose option exists.

## Verbose fields

The `-v` option adds several lines. The `in-pack` line counts objects stored inside packfiles, and the `packs` line counts the packfiles themselves. The `size-pack` line shows how much space those packs use. The `prune-packable` line counts loose objects that already exist in a pack, which means they are redundant copies, and the `garbage` line counts files in the object directory that git does not recognise. The `size-garbage` line gives the space consumed by those unknown files. A large garbage figure often points to an interrupted operation that left temporary data behind.

## Human-readable sizes

The `-H` option switches the sizes to units such as mebibytes or gibibytes, which is easier to scan than a large number of kibibytes. It can be combined with `-v` as in the example below. Only the sizes change, so scripts that parse the raw numbers should not use this flag unless they are prepared for a different format.

```sh
git count-objects -vH
```

## Reading the numbers together

A high loose count alongside a small pack size usually means that the repository has never been repacked, and the loose objects are compressed individually and so take more room than they would in a pack. A large prune-packable figure means that some loose copies are already duplicated, so a repack will reclaim the space without losing data. A pack count that keeps growing across several fetches suggests that each fetch adds a new pack, which is normal but eventually worth consolidating.

## When to take action

Most repositories benefit from running the garbage collector on a schedule rather than tuning them by hand. The `git gc` command repacks, removes redundant loose objects, and prunes unreachable ones that are old enough. If you only want the repack without the wider cleanup, the repack command with its delete option removes the loose copies that a new pack has absorbed. Before any destructive step on a shared repository, take a fresh clone or a backup, because pruning removes objects that no reference still names.

## Limits of the report

The numbers describe only the local object database. They do not show the size of the working tree, the reflog, or refs, and they do not reflect objects held by a remote. A shallow clone will show a smaller pack than the full project history would occupy, so compare like with like when judging growth over time.

A useful habit is to record the verbose output once a week and compare the size-pack figure over time. The loose count alone can jump sharply after one large fetch, so a single reading tells you little, while a trend shows whether maintenance is keeping pace with the work done in the repository.
