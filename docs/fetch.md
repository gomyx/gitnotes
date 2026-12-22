# git fetch: downloading remote commits without touching your branches

`git fetch` contacts a remote, downloads the objects it does not yet have, and updates the remote-tracking refs under `refs/remotes/`, while leaving your local branches and working tree unchanged.

## What happens during a fetch

The command takes an optional remote name and an optional refspec. With no arguments it uses the remote configured for the current branch, or `origin` if none is set. Each refspec maps remote refs onto local names. The default mapping stores `refs/heads/*` from the remote under `refs/remotes/<remote>/*` locally. Objects arrive first, then the tracking refs move forward, and the command writes the names it saw into `.git/FETCH_HEAD` so that a later merge can find them.

Because nothing is merged, the result is safe to inspect. You can compare `main` with `origin/main` and decide what to do next. `git pull` is simply a fetch followed by a merge or rebase, so the two commands are easy to confuse. Using fetch first keeps the decision in your hands.

## Options that change scope

`--all` fetches from every configured remote. `--prune` (short form `-p`) removes remote-tracking refs whose counterparts have disappeared on the server, which keeps `git branch -r` from accumulating stale names. `--tags` fetches all tags, while `--no-tags` stops tags from being pulled in automatically.

`--depth=<n>` limits history to the most recent commits on each fetched branch, which speeds up large clones at the cost of a shallow history. `--unshallow` converts a shallow repository back into a complete one. `--filter=blob:none` requests a partial clone-style fetch that skips file contents until they are needed. `--dry-run` reports what would change without writing anything, which is useful before pruning.

`--recurse-submodules` extends the fetch into submodules, and `--jobs=<n>` parallelises that work when many submodules are present.

## Worked example

```
$ git fetch --prune origin
$ git log --oneline main..origin/main
$ git diff --stat HEAD origin/main
```

The first command refreshes every remote-tracking ref on `origin` and drops those that the server no longer has. The second lists commits that exist upstream but are not yet on your `main`. The third summarises the file changes that a fast-forward or merge would bring in. None of these commands alter the branch you have checked out.

## Refspecs and FETCH_HEAD

A refspec such as `+refs/heads/*:refs/remotes/origin/*` may begin with a plus sign, which permits non-fast-forward updates of the tracking refs. Naming a branch on the command line, as in `git fetch origin topic`, also records the result in `.git/FETCH_HEAD`, listing each ref the command touched and where it came from. Running `git merge FETCH_HEAD` merges that content without giving it a local branch name first.

## Mistakes to avoid

Assuming a fetch updates your current branch is the most common misunderstanding. It does not. After fetching, `main` still points where it did before, and only `origin/main` has moved.

Pruning by accident can remove remote-tracking branches you still reference in scripts. Run with `--dry-run` first if the list matters to you.

A shallow fetch can make later operations surprising. Commands such as `git log` or `git blame` show only the fetched depth, and deepening the history requires another fetch with `--unshallow` or a larger `--deepen`.

Finally, remember that tags pointing at new commits may arrive with the fetch, while tags you deleted upstream remain locally until you remove them yourself. Check `git tag` after a prune if tag names matter for your release process.
