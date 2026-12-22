# Listing, creating, and deleting branches

`git branch` lists branches, creates them, renames them, sets their upstreams, and removes them. Its real work is simple, but several of its flags change what gets deleted or shown, so the details matter.

## Listing

With no arguments, `git branch` prints local branches and marks the current one with an asterisk. Adding `-v` shows the abbreviated commit and its subject, and `-vv` also reports the upstream and how far the branch is ahead or behind it. `-r` lists remote-tracking branches, and `-a` lists both kinds. Filters narrow the output: `--merged` and `--no-merged` select branches by whether their tip is reachable from a named commit, and `--contains <commit>` selects branches that include a given commit. These are the usual way to find stale branches before a cleanup.

```sh
git branch --merged main
git branch -vv --sort=-committerdate
```

The first command lists branches already merged into `main`, which are the safe candidates for removal. The second sorts the verbose listing so that recently active branches appear first.

## Creating and tracking

`git branch <name> [<start-point>]` creates a branch without switching to it. Switching is a separate step with `git switch`. To make a local branch follow a remote one, use `-u`, as in `git branch -u origin/feature`, or pass `--track` when creating it. The tracking relationship is what lets `git status` report divergence and what lets a bare `git pull` know where to fetch from.

## Deleting safely

Lowercase `-d` refuses to delete a branch unless its commits are merged into the current branch or its upstream. This check protects work, and it is the flag to prefer. Uppercase `-D` deletes unconditionally. Commits that become unreachable are still recoverable through the reflog for a while, but a stale reflog entry expires, and relying on that is fragile.

Deleting a branch on the remote is a separate operation. `git branch -d` removes only the local ref, and a remote-tracking ref may linger until the next fetch prunes it.

## Reviewing before a bulk cleanup

Before deleting in bulk, write the candidate list to a file and read it. A pattern such as `git branch --merged main` filtered to exclude release and long-lived names keeps important branches out of the list. Deleting in a loop with `-D` is the step that loses work, so review the list first and record each tip hash, which lets any branch be recreated later with `git branch <name> <hash>`.

## Renaming and tracking names

`git branch -m old new` renames a local branch along with its reflog. The remote keeps the old name, so the renamed branch needs an explicit upstream. Push it under the new name and then run `git branch -u origin/new-name`. Leaving the old upstream in place makes status compare against a branch that no longer matches what you are doing.

## Mistakes to avoid

Do not assume `-d` checks against `main`. It checks against the commit you have checked out, plus the upstream when one is configured. Running it from an unrelated branch can refuse a merge you believed was done.

Do not rename a branch that others have checked out without telling them. `git branch -m` changes the name locally and leaves the remote ref in place, so the remote needs its own push and delete.

Do not use the `--contains` filter alone to decide that a fix has shipped. It shows branches that include a commit, which says nothing about whether the release containing it has been tagged.

Be careful with names that look like options. A branch named `-` or one beginning with a dash can be mistaken for a flag, so use `--` or quote the name explicitly when scripting.
