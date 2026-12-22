# git worktree

git worktree lets one repository have several working directories checked out at once, each on its own branch or on a detached commit.

## Subcommands

The command has eight subcommands: `add`, `list`, `lock`, `move`, `prune`, `remove`, `repair`, and `unlock`. All of them operate on the repository's shared object store, so a commit made in one worktree is visible in every other one immediately. Each linked worktree keeps its own `HEAD` and index, which is why two directories can sit on different branches without interfering.

## Adding a worktree

The usage line is `git worktree add [-f] [--detach] [--checkout] [--lock [--reason <string>]] [--orphan] [(-b | -B) <new-branch>] <path> [<commit-ish>]`. With `-b`, the command creates a new branch at the commit you name, and `-B` does the same but resets a branch that already exists. `--detach` checks out the commit without a branch, which suits quick reviews. `--orphan` makes a worktree whose branch starts with no history. Git refuses to check the same branch out in two worktrees at once unless you pass `-f`, and that refusal protects you from two directories committing to one branch.

## Listing and inspecting

`git worktree list` prints each worktree with its path, its commit, and its branch or detached state. The `-v` option adds more detail about locks and prunable entries. For scripts, `--porcelain` gives a stable line-based format, and adding `-z` makes the records null-separated so unusual path names survive.

## Moving, locking, and removing

`git worktree move` relocates a linked worktree and updates the repository's record of it. `lock` marks a worktree as not to be pruned, and `--reason` records why, which helps the next person who finds it. `unlock` clears that mark. `git worktree remove` deletes the working directory, and it refuses when the tree has local changes or is locked. Add `-f` only after you have confirmed that the changes are disposable.

```sh
git worktree add -b hotfix ../project-hotfix origin/main
git worktree list -v
git worktree remove ../project-hotfix
git worktree prune -n -v
```

The last line is a dry run, so it reports stale administrative entries without deleting them.

## Repairing and pruning

If a worktree directory is deleted by hand, the repository still holds its administrative files, and `git worktree prune` removes them once the directory is gone. The `-n` and `-v` options show what would be removed first, and `--expire` limits pruning to entries older than a given time. When a directory has been moved outside the command, `git worktree repair` rewrites the links in both directions, which is safer than editing the files yourself.

## Mistakes to avoid

Deleting a worktree directory with `rm -r` leaves its entry in the repository until you prune, and `git worktree list` will show it as prunable in the meantime. Forcing a branch into a second worktree defeats the protection that stops two checkouts from diverging, so prefer `--detach` for a throwaway look at another commit. Remember that the stash list is shared across worktrees, so a stash saved in one directory appears in all of them, while each worktree keeps its own `HEAD` reflog.
