# Switching commits and restoring files with git checkout

`git checkout` moves HEAD to another branch or commit and updates the working tree to match. It also restores individual files from the index or from a named commit. The same command does both jobs, which is the source of most of its confusion, so the modes deserve separate treatment.

## Switching branches

With a single branch name, the command updates HEAD and the working tree. Local changes that do not conflict with the target carry over. Changes that would be overwritten stop the operation with a message listing the affected files. `git switch` performs the branch-only half of this job with narrower behavior, and many people now prefer it for that reason.

Creating `hotfix/session-timeout` from `origin/release-4.2` with `-b` makes the branch and switches to it in one step.

This creates a new branch starting at the remote release line and switches to it in one step. The `-B` variant does the same but resets the branch if it already exists, which is risky when that branch holds unpublished commits.

## Detached HEAD

Naming a commit, tag, or remote-tracking ref instead of a branch leaves HEAD detached. Commits made in that state belong to no branch, and they are easy to lose once you switch away. The `-d` flag makes the detachment explicit. If you find yourself on a detached HEAD after wanting a branch, `git checkout -b <name>` at that point saves the commits.

## Restoring files

When a pathspec follows a `--`, the command copies files from the index, or from a tree-ish if one is named, into the working tree. This overwrites the local edits to those files. The `--` separator matters: without it, a path that shares a name with a branch is ambiguous, and Git may switch branches instead of restoring the file.

```sh
git checkout -- src/cache/lru.c
git checkout HEAD~2 -- docs/install.md
```

The first line discards local changes to one file. The second brings back that file as it stood two commits earlier, without changing HEAD.

## Useful flags

`-p` lets you pick individual hunks interactively when restoring from a tree-ish, which is a way to take part of a change. `--orphan <name>` creates a branch with no history, useful for starting a separate line of work such as generated documentation. `-` as the argument returns to the previously checked-out branch, which is faster than retyping a name.

## Choosing between checkout and restore

Newer Git releases provide `restore` and `switch`, which cover the two jobs this command combines. `restore` copies files from the index or a commit and never moves HEAD. `switch` changes branches only. Using them keeps intent visible in scripts, because a command that reads as a restore cannot accidentally change the branch you are on.

## Reading the tracking message

When checkout moves to a branch that tracks a remote, it reports how far the branch is ahead or behind. That message reflects the upstream as last fetched, so run `git fetch` first when you want current numbers. If a branch name does not exist locally but matches a remote-tracking branch, checkout creates a local branch that tracks it, which is the default `--guess` behavior.

## Mistakes to avoid

Do not run `git checkout -- <path>` casually. It discards uncommitted edits to that path with no recovery except the editor's own history, so check `git diff` first.

Do not assume the switch preserved untracked files. Untracked files are left alone, but a branch that tracks the same path under a different name can make them collide.

Do not confuse `-f` with a safety net. It discards local modifications that would otherwise block the switch.

Do not use the detached state for long-running work. Create a branch as soon as you want to keep the commits.
