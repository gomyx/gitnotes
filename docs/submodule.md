# git submodule

submodule records other repositories inside a parent repository as pinned commits, so a project can depend on a specific version of a sibling codebase without copying its files.

## How a submodule is recorded

A submodule occupies one path in the parent's tree, but the entry stores a commit id rather than file contents. The mapping from path to remote URL lives in .gitmodules, a tracked file you commit like any other. The parent therefore always knows which commit of each dependency is in use, and checking out an older parent commit brings back the older pointers.

When you clone the parent, the submodule directories exist but stay empty until you initialize and fetch them. That surprises most new contributors, and it is why the recursive clone and update forms exist.

## Subcommands

add registers a repository at a path, writes the entry into .gitmodules, and stages both. init copies the URLs from .gitmodules into local configuration so that update knows where to fetch from. update checks each submodule out at the commit the parent records. status lists each submodule with its recorded commit, prefixed by a symbol showing whether it is missing, mismatched, or clean. foreach runs a shell command inside every submodule, and sync propagates URL edits from .gitmodules after someone changes them.

--recursive descends into nested submodules. --remote on update fetches the tip of the tracking branch instead of the recorded commit. The first form keeps the parent reproducible; the second moves it forward and needs a commit in the parent afterwards.

## Choosing a tracking branch

The branch setting in .gitmodules tells update --remote which branch to follow, and it is unrelated to the commit the parent records. A submodule without a configured branch falls back to the remote's default branch when --remote is used. Setting the branch explicitly with git submodule set-branch keeps a fast-moving dependency tied to one release line.

Between updates the recorded commit does not change. A bump happens only when someone runs update with --remote and then commits the new pointer.

## Two checks

Bring a freshly cloned parent fully up to date, including nested submodules:

```sh
git submodule update --init --recursive
```

Afterwards, status --recursive confirms that each submodule sits at the commit the parent expects.

## Common mistakes

Running update leaves each submodule on a detached HEAD at the recorded commit. Commits made there belong to no branch, so create or switch to a branch inside the submodule before doing real work.

After changing a submodule, the parent does not notice until you stage the new pointer. Forgetting that step means teammates receive the old commit and your change appears to vanish for them.

Removing a submodule takes several steps: deinit, removing the directory, and deleting the entry from .gitmodules and the index. Skipping one leaves stale configuration that confuses later clones.

## Moving a submodule's URL

When a dependency moves to a new host, edit .gitmodules and run sync so the local configuration follows. Without sync, init keeps the old URL in local configuration, and updates keep fetching from the previous location until someone notices the failure.

## Reading status symbols

Each line of status begins with a symbol. A leading space means the submodule is checked out at the commit the parent records, a plus sign means a different commit is checked out, and a minus sign means the submodule is not initialized. A capital U marks a conflict in the submodule pointer. Reading the symbol first avoids running update when the real problem is an unpushed commit inside the submodule.
