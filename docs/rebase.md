# Replaying commits with git rebase

`git rebase` replays a series of commits onto a new base, producing copies with new hashes, and it is the tool behind everything from tidying a branch before review to moving work onto a newer mainline.

## What replay means

Rebase takes the commits that are on your branch but not on the target, sets the branch back to the target, and then applies each of those commits in turn. Every applied commit becomes a new object with a new ID, because its parent has changed. The content of each change is kept, but the history underneath it is different, which is why rebasing a branch that other people have built on causes trouble for them.

If an application produces a conflict, the rebase pauses and waits. You resolve the conflict in the working tree, stage the result, and then tell the command to continue, abort, or skip the commit in question.

## Interactive mode

The `-i` flag opens an editor listing the commits to be replayed, and you choose what happens to each one. `pick` keeps a commit as it is, `reword` changes its message, `edit` stops after applying it so that you can amend it, `squash` folds it into the previous commit and keeps both messages, `fixup` folds it in and discards its message, and `drop` removes it entirely. Reordering the lines reorders the commits. The `--autosquash` option arranges any commits whose subjects begin with `fixup!` or `squash!` directly beneath their targets, which pairs well with `git commit --fixup`.

Use `--exec` or `-x` when you want a command, such as a test run, executed after each commit is applied. The rebase stops if that command fails, which makes it a practical way to confirm that every intermediate commit still builds.

## Worked example

The following tidies the last four commits on a feature branch, then moves the branch onto a new base, and finally resumes after resolving a conflict:

```shell
git rebase -i --autosquash HEAD~4
git rebase --onto main feature-base feature
git rebase --continue
```

The `--onto` form takes the commits after `feature-base` and replays them onto `main`, which is the right tool when the branch was cut from an older point and you want to shed that base. The final command is run after you resolve a conflict and stage the files, and it resumes the replay where it stopped.

## Rules that prevent trouble

Do not rebase commits that others have already fetched and built on, unless you coordinate with them first, because their history will no longer match yours. After rebasing a branch you have pushed, publish the result with `git push --force-with-lease`, which refuses to overwrite a remote tip that you have not seen.

Keep a way back. `git rebase --abort` returns the branch to the state it had before the command started, and the reflog records the old tip if you finish the rebase and later change your mind. The `ORIG_HEAD` ref also points at the previous tip immediately after a rebase, so `git reset --hard ORIG_HEAD` is a reliable undo as long as you have not made other moves since.

Choosing the base deserves deliberate thought. Rebasing onto the tip of the target branch is the common case, but a series cut from an older release may need that older point as the upstream argument so that only your commits are replayed. Naming the upstream explicitly with `git rebase <upstream>` removes guesswork. The configuration-derived default may not match what you intend when a branch has been merged into and out of several times.

When a replay produces many conflicts, consider whether the branch is simply too large. A series that conflicts at every step often reflects a wide divergence from the target, and narrowing the scope before rebasing can turn a painful session into a manageable one. Aborting costs nothing, so it is reasonable to stop, inspect the changes, and restart with a clearer plan. Note the original tip before starting so that comparing results later is straightforward.
