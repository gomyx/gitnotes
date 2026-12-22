# git switch

switch changes the current branch and updates the working tree to match it. It was added as a narrower alternative to the branch-changing role of checkout.

## Scope of the command

switch does one job: it moves HEAD to a branch, or creates a branch and moves to it. It accepts no file paths, so it cannot discard edits to individual files the way checkout can when given a path. That separation is the main reason to prefer it in everyday use. Checkout remains the tool for restoring file contents from another commit.

If the target branch does not exist and you did not ask for creation, switch reports an error and suggests the closest match, which helps with typos in branch names.

## Options

-c (--create) makes a new branch pointing at the current commit, or at a start point given after the name, which is optional, and switches to it. -C (--force-create) does the same but resets an existing branch of that name to the start point, discarding whatever that branch pointed to. -d (--detach) moves HEAD to a commit without a branch, the right tool for inspecting an old release. --orphan starts a new history with no parents and an empty index.

-t (--track) sets the upstream of a new branch created from a remote-tracking ref. -m (--merge) keeps local modifications across the switch by merging them into the target, and -f (--force) throws them away. The argument - names the previously checked-out branch, which makes back-and-forth between two lines of work quick.

## Starting and returning

Start a fix from the latest remote main, tracking the remote branch of the same name:

```sh
git switch -c fix/session-timeout --track origin/main
```

Detaching is the way to look at a tagged release without creating a branch. Return to the previous branch with git switch - once you are done.

## Checking before you switch

git status before a switch shows whether local edits would block it. A commit or git stash push clears the way. Switching does not move untracked files out of the target's path, so an untracked local file that the target branch also contains can stop the switch with a message about overwriting it. Renaming or removing that file resolves the conflict without losing work.

## Where people get stuck

Local changes that touch a file differing between the current branch and the target stop the switch, and git lists those files. Adding -m carries edits across, but it can conflict in the same place you were already editing, so read its output carefully.

Using -C on a branch with unpushed commits makes those commits unreachable from that name immediately. They remain in the object store, but finding them later means using the reflog, so confirm the branch is expendable first.

A detached HEAD is easy to leave behind. Commits made on it are reachable only while you stay there, so create a branch with switch -c before moving on.

## Relation to checkout

switch and checkout overlap on branch changes, and they differ in one visible way: switch refuses to take a path argument, so a mistake cannot overwrite a file by accident. Scripts written against checkout can usually move to switch for branch work and keep checkout for restoring files.

## Scripting branch changes

In scripts, use the quiet flag when only the exit status matters, and check the result rather than parsing messages, since their wording changes between releases. Creating a branch with -c fails when the name exists, which makes it a safe guard. Use -C only when replacing the branch is the intent.
