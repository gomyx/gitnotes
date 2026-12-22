# git repack: consolidating loose objects into packfiles
git repack gathers loose objects and existing packfiles into new packs, which keeps a repository's object store compact and quick to read.
Repacking changes only storage layout; reachable history stays the same. The sections below describe what gets written, the flags worth knowing, a worked run with its checks, and the situations where running it causes trouble.

## What gets written
Each run writes a new pack containing the objects it was asked to include. With -a, that means every reachable object. Without -a, only objects not already in a pack are packed, which is the cheaper, incremental form. The -d flag removes packs that the new pack has made redundant once the new one is in place. Without -d, old packs remain next to the new one, and the object count doubles for a while.

Loose objects that are reachable get packed. Unreachable loose objects are left alone unless you ask for them to be kept loose or pruned with the separate options described below.

## Flags people use
- -a packs everything reachable into one pack
- -d deletes packs that are now redundant
- -f passes --no-reuse-delta to the packer, which recomputes deltas instead of copying them; slower, but it can shrink a badly delta-chained history
- -A turns unreachable objects loose rather than discarding them, which keeps recent work recoverable
- --window=<n> and --depth=<n> control how far the delta search looks and how long a delta chain may grow
- --geometric=<n> keeps pack sizes in a geometric progression, so repeated incremental runs stay cheap
- --write-bitmap-index builds a reachability index that speeds up clones and fetches on the server side
- -q suppresses progress output, which helps in scripts

## Worked example
Consolidate a repository, then confirm the effect:

```sh
git count-objects -v
git repack -a -d -q --window=50 --depth=50 --write-bitmap-index
git count-objects -v
git fsck --connectivity-only
```

The first and second counts show loose and packed objects before and after. The final check confirms that every reachable object is still present and connected. A clean run prints nothing beyond its own progress.

## When to leave it alone
Do not repack while another process is writing to the repository, such as a fetch or a commit running in a second terminal. The packer can miss objects that have just arrived. Wait until the other operation has exited.

Avoid -f on a large history unless you have time to spare; it recomputes every delta and can run for hours. The defaults are usually adequate.

## Mistakes to avoid
- Running with -a but without -d and then assuming space was freed. The old packs are still on disk until you remove them with -d.
- Using -A and then forgetting that the loose unreachable objects still occupy space; they are kept until a later prune removes them.
- Expecting the bitmap index to appear without -a. Bitmaps are built over the full reachable set, so an incremental run does not produce one.
- Repacking a repository that other clones depend on for their alternates, without checking the object directory paths first.
- Confusing repack with gc. gc does more, including pruning and reference packing, and it is usually the right command for routine upkeep.

If a later operation reports a missing object after a repack, stop and run `git fsck --full` before doing anything else; it lists the objects that are absent and the references that point at them.
