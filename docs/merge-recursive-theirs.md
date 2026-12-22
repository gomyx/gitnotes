# git merge-recursive-theirs: the recursive strategy favoring the incoming branch

The recursive-theirs form runs the recursive merge with the theirs tuning value, so each conflicting hunk takes the incoming branch's text while changes that do not collide with it are merged as usual from both sides.

## Mapping onto the command line

No standalone executable carries this name in modern Git. The result is produced by selecting the recursive strategy and adding the theirs value, which together look like git merge -s recursive -X theirs. The pair is what a shell history or a runbook should contain, because the single name suggests a separate tool that does not exist.

A script that accepts a strategy option from a configuration file should validate the value before passing it along. An unrecognized option makes the merge fail with a message that points at the merge itself, which makes the misconfiguration hard to find.

## Effect on a merge

The option operates per hunk, not per file. When both branches edit the same lines, the incoming text is chosen; when they edit different lines of the same file, both edits survive, which is the normal behavior of a three-way merge. Files that exist only on the incoming side are added, and deletions made on that side are applied. Because the decision happens inside the content merge, the result looks like an ordinary successful merge, and the only trace of the choice is the content of the merge commit.

## Example

```sh
git switch feature/vendor-update
git merge -s recursive -X theirs upstream/main
git diff HEAD^2 HEAD --stat
```

The last command compares the merge result against the incoming tip. Files that appear in that comparison are the ones where something on your branch was replaced or dropped, so reviewing that list is the quickest way to confirm the outcome.

## Where it is useful

A common case is a vendored or generated area where the upstream is always right and local edits are accidental. Another is taking a fresh upstream when your branch carries only a few stale copies of the same lines. It is not appropriate when your branch holds deliberate fixes that the upstream has not yet absorbed, because those fixes will vanish from the conflicting hunks without any warning in the output.

Before running the merge, list the paths where both sides would collide by running git merge-tree --write-tree --name-only with the two tips. That output names the files whose conflicting regions the option will decide, so a reviewer can check them first.

It also suits a read-only mirror of an upstream, where the local side has no edits worth keeping and the goal is simply to end up with the incoming content.

## Common errors

Confusing this with checking out the incoming version of a whole file is an easy mistake. That command replaces everything in the file, while the merge option keeps your non-conflicting edits. Another error is assuming theirs means the branch named on the command line in every case; it means the side being merged in, which is the branch you name, so the meaning reverses if you run the merge from the other branch. Finally, do not use the option to paper over a conflict you have not understood; read the conflicting region first, because the option will choose without asking.

The checkout command has its own theirs flag for conflicted files, and it replaces the whole file instead of a single hunk. Scripts that mix the two should say in a comment which behavior they want, because the names look interchangeable.
