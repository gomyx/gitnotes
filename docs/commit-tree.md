# git commit-tree: writing a commit object from an existing tree

Git commit-tree is a plumbing command that creates a commit object from a tree you name, prints the new commit's hash, and leaves every branch, tag, and HEAD exactly where it was.

## Inputs the command expects

The first argument is the tree object, which is normally a hash that another plumbing command produced. Each `-p` option names a parent commit, and repeating the option creates a merge commit with several parents. The message comes from `-m` or `-F`, or, when neither is given, from standard input. Author and committer identities come from environment variables such as the author name and date variables, falling back to the values in your configuration. Because the command never touches the working tree, it can be run from anywhere inside the repository.

## Building a commit by hand

Porcelain commands bundle several steps together, and this command exposes the last one. Imagine a script that wants a snapshot of the index without changing the current branch. It can write the index to a tree, create a commit that names the current HEAD as its parent, and then decide what to do with the new hash. The message can be piped in, which avoids quoting problems with long text. Because a commit object is just data, the same tree can be wrapped in several commits with different messages without copying any files.

## Moving a reference onto the result

Creating the object does not make anything reachable. A commit with no ref pointing at it will eventually be removed by garbage collection, so the usual next step is to point a reference at the new hash. The `update-ref` plumbing command does that safely, and it can take an old value so the update fails if the reference has moved in the meantime. Using that check is a good habit in scripts that run in parallel with a developer's own work.

```sh
tree=$(git write-tree)
c=$(echo "snapshot of the index before refactor" | git commit-tree "$tree" -p HEAD)
git update-ref refs/heads/snapshot "$c"
```

## Signing and other flags

The `-S` option signs the new commit when a signing key is configured, using the same signing machinery as the porcelain commit command. The `-F` option reads the message from a file, which is preferable when the text contains many quotes or newlines. Because hooks belong to the porcelain layer, the commit-msg and pre-commit hooks do not run here, so a script that relies on a hook must run it explicitly.

## Things the command will not do

It does not stage files, it does not check that the message follows a project convention, and it does not update the index or the working tree. It also does not notice if you create a commit that duplicates an existing one, because the object store is content addressed and an identical commit simply yields the same hash. Remember that the hash is derived from the tree, the parents, the identities, the timestamps, and the message, so a script that expects a reproducible hash must pin the dates through the environment variables.

## Cleaning up after experiments

Objects created this way remain until garbage collection runs and their reflog entries, if any, expire. If you created a temporary branch with the reference update, delete it with the branch deletion command once you have finished. Leaving stray refs behind is the most common source of confusion later, because the snapshot appears in listings long after anyone remembers why it exists.
