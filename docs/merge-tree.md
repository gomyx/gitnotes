# git merge-tree: computing a merge without touching the working tree

git merge-tree performs a merge entirely in the object database, so it can report what a merge would produce, and whether it would conflict, without changing the index, the working tree, or any reference.

## Two forms

The modern form, with the --write-tree option, takes two branches or commits, writes the resulting tree object into the repository, and prints its object name, followed by the names of any conflicted files. Because the output is a tree object, you can compare it with other trees or create a commit from it later. The older form, given a merge base and two branches, prints a textual description of the merge in a format meant for reading rather than scripting. That older output has changed over time, so new scripts should prefer the --write-tree form.

The older form remains for compatibility. If a script must read it, pin the Git version the script runs against, because the layout of that output has changed between releases.

## Exit status

With --write-tree, the command exits 0 when the merge would be clean and 1 when it would leave conflicts. The conflict list is printed after the tree name, one path per line, and the --name-only option trims that list to paths alone. Because the command writes a tree object even when conflicts exist, the printed tree holds markers wherever a conflict was found, so the status code rather than the presence of a tree is what tells you whether the merge succeeded.

When the merge is clean, the printed tree should match the tree of a commit that the real merge later produces under the same strategy. Comparing the two object names is therefore a dependable way to confirm that a pre-check predicted the outcome.

## Example

```sh
git merge-tree --write-tree --name-only main topic/index-rework
echo "exit status: $?"
git merge-tree --write-tree --merge-base=$(git merge-base main topic/index-rework) main topic/index-rework
```

The first call shows which files would conflict if topic/index-rework were merged into main right now. The second supplies an explicit merge base, which is useful when the default base computation is not the one you want, for instance when comparing against a release point rather than the current common ancestor.

The first line of output is always the tree name, and any conflicted paths follow it. A script that needs only the paths should skip that first line rather than match on the whole output.

## Using it in workflows

A common use is a pre-merge check in a review tool or a continuous integration step that asks whether a branch still merges cleanly with its target, without disturbing a developer's checkout. Because the command writes new objects, a repository that runs it often will accumulate unreferenced trees, which the usual cleanup commands remove later. It is also the right tool for experiments that try several orderings of topics, since no state changes between attempts.

Results are deterministic for a given pair of inputs, so a cache keyed on the two tree names can store the answer and skip repeated checks on a busy server.

## Pitfalls

Treating the printed tree as a finished result when the exit status is 1 is a mistake, since its conflict regions are not resolved. Passing two commits in the wrong order changes which side counts as ours in the markers, so keep the order consistent across the scripts that consume the output. Finally, the textual form of the older command is not a stable interface, and parsing it will break in a future release.
