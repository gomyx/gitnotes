# git revert: undoing a published commit with a new commit
git revert creates a fresh commit whose content is the inverse of an earlier commit, so the original change stays in history while its effect on the tree is cancelled.
That property is why it is the right tool for commits other people have already pulled, where rewriting history would cause trouble. The sections below cover when to choose it over reset, the merge option, how a multi-step revert is controlled, and a worked set of commands.

## Choosing it over reset
Reset rewrites a branch, which is safe only on unshared work. Revert adds a commit, so any clone that has the original can fetch the undo without conflict. Use revert for anything that has left your machine, and keep reset for local cleanup.

The new commit's message names the reverted commit's subject and identifier by default, which makes the history self-explanatory to a later reader.

## Merge commits
Reverting a merge requires telling Git which parent represents the mainline. The -m option takes the parent number, counted from one, and the revert keeps that side's content while undoing the changes the merge brought in. Without -m, the command refuses to guess.

Reverting a merge is reversible only in a limited sense: a later merge of the same branch will not re-include the reverted changes unless the revert itself is reverted first. Keep that in mind when a feature is being brought back.

## Controlling the sequence
--no-commit applies the inverse changes to the index and working tree without creating commits, so several reverts can be combined into one commit. --no-edit accepts the default message without opening an editor. When a conflict stops the operation, --continue resumes after you resolve it, --skip drops the current commit, and --abort returns to the state before the revert began.

## Worked example
Revert one commit with its default message, then combine two more into a single uncommitted change for review:

```sh
git revert --no-edit 3f9c2ab
git revert --no-commit HEAD~3
git revert --no-commit HEAD~2
git diff --cached --stat
git commit -m "Revert the two experimental parser changes"
```

The first command creates its own commit at once. The following two stage their inverses without committing, so the combined effect can be checked with the staged diff before one commit records it.

## Reverting a range
A range such as older..newer reverts each commit in it, newest first, which keeps the inverse changes stacked in the right order. Each commit becomes its own revert commit unless --no-commit is given. If a conflict arises partway through, the sequence pauses, and --continue or --abort decides what happens next. Plan a long range in small pieces so that each conflict stays easy to read.

## Mistakes to avoid
- Reverting a merge without -m. The command stops and reports that the commit is a merge.
- Reverting a revert and expecting the original feature to behave as before. The interaction with later merges can produce surprises, so review the result.
- Using --no-commit and then switching branches. The staged inverse changes come along and mix with unrelated work.
- Assuming a revert removes the commit from history. The original stays, and so does its content in the object store.
- Resolving a conflict and then running --continue without staging the resolved file. The operation then fails on the same file.

After a revert, `git log --oneline -3` shows the new commit and the one it inverted, which is the quickest confirmation that the history reads the way you intended.
