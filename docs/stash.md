# git stash

stash sets aside uncommitted changes on a stack of saved states, so you can switch context and return to exactly the work you left.

## The stack model

Each stash entry is a commit that captures the staged and unstaged state at the moment you saved it. Entries form a list named stash@{0}, stash@{1}, and so on, newest first. Because entries are ordinary commits, they survive checkouts and can be inspected like any other object. The list lives in the reflog of refs/stash, which is why a dropped entry can sometimes be recovered with git fsck while its commit remains unreachable.

Stashing returns the working tree to the state of HEAD. Tracked modifications are removed from the working copy by default, while untracked and ignored files stay in place unless you ask otherwise.

## Subcommands and the flags they take

push is the form to use today. It accepts -m to label an entry, -p (--patch) to choose hunks interactively, and -k (--keep-index) to leave the staged changes in place while saving the rest. -u (--include-untracked) saves new files as well, and -a (--all) also saves ignored ones. Paths after a double dash limit the save to those files.

pop applies the newest entry and removes it when the apply succeeds; apply does the same but keeps the entry. --index restores the staged state as well as the working copy. list, show, drop, branch, and clear manage the stack. branch creates a new branch from the commit where the stash was taken.

## Naming and inspecting entries

push -m attaches a label that list displays, which makes an entry easy to find later. Without a label, list shows the commit message of the checkout that was current when the stash was taken, which is less useful after several switches. show prints a diffstat by default, so add -p when you want the patch.

Entries are numbered relative to the current stack, so stash@{1} means something different after another push. Read the list immediately before using a number in a script.

## A context switch

Park an unfinished change to the parser under a label, handle a hotfix, then come back:

```sh
git stash push -m "parser: half-done lexer" -- src/parser.c
git switch hotfix/null-deref
git switch -
git stash pop
```

Here the hotfix work sits between the save and the restore; in a real session it would include a commit before switching back.

## Failure modes

When pop meets a conflict, git leaves the entry in the list so nothing is lost. You must resolve the files and drop the entry yourself. Running pop again at that point applies the same changes a second time on top of the first attempt.

Untracked files are not stashed without -u, so a new file can stay behind and block a later checkout. Ignored build output needs -a, and saving a large ignored directory can be slow.

drop and clear remove entries from the list permanently. The objects remain until garbage collection, but recovering them means searching dangling commits, so name the entry explicitly when you drop it.

## Stash and untracked files

A stash taken with -u stores untracked files in an extra commit recorded as a parent of the stash commit. Restoring such an entry with pop recreates those files, and an existing file with the same name blocks the restore. Check for conflicting untracked files before popping an entry that was saved with -u.

## Testing the staged state

Saving with -k leaves the staged changes alone, so a test run can use exactly what is staged. That helps check that a commit stands alone: stash the unstaged remainder, run the tests, then pop. A pop without --index restores the working copy but not the staged split, which is why the flag exists.
