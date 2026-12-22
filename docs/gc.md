# git gc: packing loose objects and pruning what nothing references

`git gc` cleans up a repository by packing loose objects into pack files, removing redundant packs, expiring old reflog entries, and deleting objects that no reference can reach any longer.

## What a collection does

Every commit, tree, and blob that is created on its own starts life as a loose object, a separate compressed file. Over time a repository accumulates thousands of them, and reading them is slower than reading a single pack that stores related objects with delta compression. The command consolidates them into packs, repacks existing packs when that helps, and writes an index for fast lookup. It then prunes unreachable objects that are older than a grace period, so that work from a recent rebase or a failed operation can still be recovered.

Reflog entries are expired on a schedule as well. Those entries are the record of where each ref pointed over time, and expiring them is what finally allows old history to become unreachable and eligible for pruning.

## Options and their effects

`--auto` runs the command only when a threshold is exceeded, which is how Git triggers collection after many commands. `--aggressive` asks for a deeper repack that tries harder to find good deltas, at a cost in time that can be large on big histories. `--prune=<date>` sets the age before unreachable objects are removed, and `--no-prune` keeps them entirely. `--keep-largest-pack` retains the biggest existing pack and repacks everything else, which can save time when one pack is already the bulk of the data. `--quiet` suppresses progress reporting, and `--force` lets a collection run even when another instance appears to be in progress.

Configuration keys give the same control without flags. `gc.auto` sets the loose-object threshold that triggers an automatic run, `gc.pruneExpire` sets the default prune age, and `gc.reflogExpire` controls how long reflog entries survive. Setting these in the repository's configuration makes behaviour predictable for everyone who uses it.

## Worked example

```
$ git count-objects -v
$ git gc --prune=2.weeks.ago --quiet
$ git count-objects -v
```

The first call reports how many loose objects and packs exist. The collection then packs what it can and prunes objects that have been unreachable for longer than the stated period. The second call shows the drop in loose objects, which is the most visible sign that the run did its job. Comparing the two outputs is the easiest way to judge whether a collection was worthwhile.

## Mistakes to avoid

Running `--aggressive` routinely wastes time. The extra effort pays off on repositories with unusually poor compression, and on most work trees the default run is just as effective.

Pruning with a very short age removes objects that a concurrent operation may still need. Keep the default grace period unless you have a specific reason to shorten it, and avoid running collections during a long rebase.

Expecting collection to shrink a repository's history is mistaken. It removes unreachable data and compresses what remains, but reachable history stays. Reducing size beyond that means rewriting history, which is a separate operation.

Finally, newer installations schedule maintenance through the `git maintenance` command, which runs collection along with other tasks. If your setup already uses it, avoid also running a separate collection on the same schedule, since the two can contend for the same locks.
