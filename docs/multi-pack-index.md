# git multi-pack-index: one index over many pack files

git multi-pack-index maintains a single index that covers every pack file in an object store, so that lookups no longer need to probe each pack in turn, which matters in repositories that have accumulated many packs.

## What the index is for

Git normally finds an object by checking the index of each pack in order until it finds a match. When a repository holds dozens or hundreds of packs, that search becomes a noticeable cost for commands that touch many objects, such as log walks and fetches. The multi-pack index stores one combined table of object names and the pack each one lives in, so a single lookup answers the question. It is an optimization only; a repository works without it, and removing the file is always safe.

The index pays off most when the pack count is modest. The effective pattern is to repack small packs into larger ones and then rewrite the index once, rather than rewriting it after every fetch that adds a pack.

## Subcommands

The write subcommand creates or rewrites the index from the packs currently present. The verify subcommand checks that the index agrees with the packs on disk and reports any mismatch. The expire subcommand removes packs whose objects are all covered by other packs, and the repack subcommand combines several small packs into one larger pack, guided by a batch size. Each of these works on the object directory of the current repository unless --object-dir points somewhere else, which is useful for maintenance scripts that operate on bare mirrors.

```sh
git multi-pack-index write --progress
git multi-pack-index verify
git multi-pack-index expire
git multi-pack-index repack --batch-size=536870912
```

The batch size in the last line is given in bytes and sets how much pack data a repack pass may combine. Choose a value that fits comfortably in memory on the machine, since larger batches give better compression at higher cost.

The write step accepts the progress options, and scheduled jobs usually turn progress off so that logs stay clean while interactive use keeps the progress line.

## Interaction with other maintenance

The index is designed to work alongside pack maintenance rather than replace it. After a repack or a fetch adds new packs, rewriting the index keeps lookups fast, and running expire afterward clears packs that no longer hold anything the index needs. Git maintenance tasks can schedule these steps so that a person does not have to remember the order. Keep in mind that a commit-graph file is a separate structure; the two help different operations, and enabling one does not enable the other.

Schedules that run prefetch and incremental repacking can leave many small packs behind between runs. A periodic rewrite of the index keeps lookups from degrading in the meantime, without requiring anyone to watch the pack count.

## Mistakes to avoid

Running write while another process is repacking the same directory can leave the index pointing at packs that have just been removed, so serialize these operations or let verify catch the problem afterward. Deleting the index file by hand is harmless, but it removes the speedup until write runs again. Finally, expecting the index to shrink disk use by itself is a mistake; it reduces lookup cost, while the repack and expire steps are what reclaim space.

A mismatch reported right after a fetch often means the index has not been rewritten since the new pack arrived. Rewrite it and verify again before treating the mismatch as corruption.
