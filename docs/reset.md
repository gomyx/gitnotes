# git reset: moving a branch and optionally rewriting index and worktree
git reset moves the current branch to a chosen commit and, depending on the mode, also rewrites the index and working tree to match, which makes it one of the most consequential commands Git offers.
Used on unpublished work it is a fast way to undo a series of commits. Used on shared history or with the wrong mode, it discards changes that cannot be recovered from the working tree alone. The sections below describe the modes, the path form, how to recover from mistakes, and a worked sequence.

## The three modes
--soft moves the branch pointer and leaves both the index and the working tree alone. The changes from the undone commits remain staged, ready to be committed again.

--mixed is the default. It moves the branch and resets the index to the target commit, but keeps the working tree. Changes from the undone commits become unstaged edits.

--hard moves the branch, resets the index, and rewrites tracked files in the working tree to match the target. Uncommitted edits to tracked files are lost.

--keep moves the branch and updates files that differ between the two commits, refusing if a changed file has local edits. It is the careful middle ground when you want to move without losing anything in progress.

## Path form
Giving a path or pathspec with no mode resets only the index entries for those paths to the named commit, which is the usual way to unstage a file. The branch does not move in this form. Combined with a mode, paths are not allowed; the mode applies to the whole tree.

## Recovering
Every move of a branch is recorded in the reflog, and reset also stores the previous tip in ORIG_HEAD. Those two references are the usual way back from a mistaken reset. Look at the reflog to find the state you want, then reset to it.

## Worked example
Undo the last commit but keep its changes staged, unstage one file, then return to the earlier state if the result is wrong:

```sh
git reset --soft HEAD~1
git reset HEAD -- notes.txt
git reflog -5
git reset --hard ORIG_HEAD
```

The first command makes the undone commit's changes ready to recommit. The second unstages a single file without moving the branch. The reflog lists recent positions so a wrong step can be identified, and the final command returns to the state recorded just before the last reset, discarding the current uncommitted edits.

## Choosing between modes in practice
Soft suits regrouping commits you are about to recommit, mixed suits re-reading changes before staging them, and hard suits discarding an attempt entirely. Keep is the mode to reach for when a branch must move while unrelated edits are in progress. It refuses rather than overwrite them, which turns a potential loss into a message.

## Mistakes to avoid
- Running --hard with uncommitted work that you care about. Stash or commit it first, because the working tree copy is not kept anywhere else.
- Resetting a branch that others have fetched. The rewritten history diverges from theirs and they will have to reconcile it.
- Assuming ORIG_HEAD is always the state you want. It records only the most recent reset or similar operation, so a second reset overwrites it.
- Combining a path with a mode and expecting the path to be limited. The command rejects that combination rather than applying it partially.
- Forgetting that objects from the discarded commits remain in the object store until garbage collection, so a lost commit can often be recovered by its identifier.

Before any destructive reset on a branch with real work, record the current tip with `git rev-parse HEAD`, which gives a known name to return to even if the reflog has moved on.
