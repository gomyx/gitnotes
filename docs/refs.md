# Refs: names that point at commits

A ref is a small named pointer whose value is an object ID, and branches, tags, remote-tracking names, and `HEAD` are all refs that git reads and writes through the same mechanism. This note covers refs as a concept and the commands that read them, rather than a single command named after the word.

## Namespaces

Refs are grouped by prefix. Names under `refs/heads/` are local branches, names under `refs/tags/` are tags, and names under `refs/remotes/` record the last known state of branches on remotes. Other prefixes hold data that is not a branch at all, such as `refs/notes/` for notes attached to objects and `refs/stash` for the stash stack. Git itself does not enforce much beyond the top-level layout, so tools and hosting setups sometimes add their own namespaces, and those appear in the same listings.

Short names are a convenience. When you type `main`, git searches a fixed list of prefixes, and an ambiguous short name can resolve to a tag rather than a branch if the two share a name. Writing the full ref name removes that ambiguity when a script depends on it.

## Symbolic refs and HEAD

Most refs hold an object ID directly, but some are symbolic, meaning they hold the name of another ref. `HEAD` is the most familiar example. On a normal checkout it contains `ref: refs/heads/main`, so moving the branch moves `HEAD` with it, and a detached `HEAD` is the case where the file holds an object ID instead of a name. The command `git symbolic-ref HEAD` reveals which branch is current, and it prints nothing useful when `HEAD` is detached, which makes it a reliable test in scripts.

## Inspecting them

`git for-each-ref` lists refs with a format string, and it accepts namespace prefixes to restrict the output. `git show-ref` prints a simpler table of names and IDs, and it can verify that a particular ref exists. Both read packed and loose refs and present the same answer either way, so prefer them over reading files under `.git/refs` directly.

```shell
git symbolic-ref HEAD
git for-each-ref --format='%(refname) %(objectname:short)' refs/heads refs/tags
```

The first line tells you which branch you are on. The second prints every local branch and tag with an abbreviated commit ID, which is a quick way to see whether two names point at the same commit before you delete one of them.

## Cleaning up stale names

Remote-tracking refs accumulate when a branch is deleted on the server but the local copy still records it. `git fetch --prune` removes those stale names as part of a fetch, and `git remote prune` does the same for one remote without contacting it for new objects. Removing a local branch with `git branch -d` deletes its ref and leaves the commits in place, while `git update-ref -d` deletes any ref by its full name, including ones that no porcelain command would touch.

Deletions are not reversible through the ref itself. The commits remain reachable only through the reflog until it expires, so a deleted name is recoverable for a while but not indefinitely. Before removing refs in bulk, list them first, and keep a copy of the names in case a later step turns out to need one of them.

Reference names are case sensitive on most file systems that git runs on, but some systems fold case. Two names that differ only in capitalization can collide when a repository moves to such a machine. Avoid creating pairs like that, and check the listing after a clone on a different platform if you rely on names containing uppercase letters.
