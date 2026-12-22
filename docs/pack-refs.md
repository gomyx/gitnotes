# Consolidating refs with pack-refs

`git pack-refs` moves loose ref files into a single `packed-refs` file, which reduces the number of files git must open when it resolves branch names, tags, and remote-tracking names.

## Loose and packed refs

Every ref can exist in two places. A loose ref is an individual file under `.git/refs`, holding the object ID the ref points at. A packed ref is an entry in `.git/packed-refs`, a plain text file with one line per ref. When both forms exist for the same name, the loose file wins, which is why packing does not change what a ref resolves to. Packing only changes where the value is stored and how cheaply git can read it.

Large repositories with thousands of tags or long-lived remote-tracking branches benefit most, because looking up a name then touches one file instead of walking a directory tree. Small repositories gain little and will not notice the difference.

## Default behaviour

By default the command packs tags, along with any refs that are already packed, and leaves ordinary local branches as loose files. Passing `--all` packs every ref, including branches and remote-tracking names. After a ref has been written into `packed-refs`, git removes the corresponding loose file, unless you ask it not to. The `--no-prune` option keeps the loose files in place, which is occasionally useful when you want a belt-and-braces copy while you test something.

Packing does not reorder history, does not create or delete commits, and does not alter the reflog. It is a storage change only, and the same refs resolve to the same objects before and after the operation.

## Worked example

The following packs every ref and then shows the first few entries of the resulting file, followed by a listing of branch names that git now reads from one place:

```shell
git pack-refs --all
head -n 5 .git/packed-refs
git for-each-ref --count=3 refs/heads
```

The `for-each-ref` command gives the same answer whether a branch is loose or packed, so the listing is a convenient way to confirm that nothing went missing. If a name you expected is absent, check whether it was ever a ref in the first place before concluding that packing lost it.

## Interaction with gc and deletion

`git gc` runs this command as one of its steps, so a repository that is garbage collected regularly rarely needs a manual pass. Deleting a ref after it has been packed is handled by git itself: the packed entry is rewritten without that name, and no stale loose file is left behind to resurrect it. Editing `packed-refs` by hand is risky for that reason, and it is better to let `git update-ref -d` or `git branch -d` perform the change.

When you script around refs, do not assume that a file exists under `.git/refs/heads` for every branch. Query the names through `git for-each-ref` or `git show-ref`, which read both forms and present a consistent view regardless of how the storage happens to be arranged at that moment.

Packing is also a useful step before copying a repository by hand. A single packed-refs file is easier to transfer than hundreds of small ref files, and it removes the risk that one of them is missed. Some tools read ref storage directly rather than through git, and those tools may not understand the packed form, so check their documentation before relying on direct file reads.

When branch names look wrong after a pack, compare the output of `git for-each-ref` with the contents of the packed file. A mismatch usually means a stale loose file was left behind by an external tool. Remove that file only after confirming that its content matches the packed entry, and the listing will return to the state you expect.
