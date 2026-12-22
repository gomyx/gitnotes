# git restore: copying file contents back from a commit or from the index
git restore takes file contents from a commit or from the index and writes them into the working tree or the index, which makes it the focused alternative to the older checkout form used for the same job.
It does not move branches or change which commit HEAD names. That narrow scope is why it is the safer choice for discarding edits to particular files. The sections below cover where content is read from, which destination is affected, interactive selection, and an example set of commands.

## Where content comes from
By default the source is the index for the working tree, and HEAD for the index when --staged is given. --source=<tree-ish> overrides either default with any commit, branch, or tag. Using a source older than HEAD brings back that version of a file without touching history, which is useful for recovering a file deleted several commits ago.

## Choosing the destination
--worktree restores the working tree, which is the default when neither flag is given. --staged restores the index, which unstages changes or resets an index entry. Both flags can be given together to set the index and working tree to the same source in one step.

Files named on the command line must follow a separator, so a file that shares a name with a branch or commit is not misread. Write the separator before the first path explicitly.

## Interactive selection
The --patch option walks through each hunk and lets you choose which changes to restore. This is the way to discard some edits in a file while keeping others. It works for either destination, so you can also use it to unstage selected hunks.

## Worked example
Bring back a file as it was two commits ago, unstage one file, and review the discards hunk by hunk across the whole tree:

```sh
git restore --source=HEAD~2 -- docs/usage.md
git restore --staged -- src/cli.c
git restore -p -- .
```

The first command overwrites the working copy of the documentation file with its state from two commits back, without changing the index or the branch. The second removes the staged state of one source file while keeping its edits. The last command steps through every change in the working tree and asks for each one, which is the safest way to clean up a large set of edits.

## Combining sources and destinations
When both --staged and --worktree are given, the same source fills both places, so the index and the working copy agree afterward. Without --source, the index supplies the working tree and HEAD supplies the index. Reading those defaults before running a command avoids most accidental overwrites, because the outcome depends entirely on which default applies.

## Mistakes to avoid
- Restoring a path without a source and losing uncommitted edits to that file. The working copy is overwritten at once and cannot be recovered from Git.
- Expecting restore to remove files that are new and untracked. It only deals with paths Git already knows.
- Using a dot as the pathspec without checking the status first, which can reach more files than intended.
- Forgetting that --staged alone does not touch the working tree. The edits remain on disk, now unstaged.
- Confusing restore with reset. Restore leaves the branch pointer alone, while reset moves it.

Before restoring a broad set of files, run `git status --short` and `git diff --stat`. Those two views show exactly which paths will be affected, and the output of `git diff --stat` after the restore confirms the effect.
