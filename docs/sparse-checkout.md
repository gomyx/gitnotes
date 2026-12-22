# git sparse-checkout

sparse-checkout restricts the working directory to a chosen subset of the tracked files, so a large repository can be used without materializing every path.

## Subcommands

The command has seven subcommands. init turns sparse checkout on and writes the current patterns, and set replaces the whole pattern list in one step. add appends paths without removing the ones already present. list prints the active patterns, and disable restores the full working tree. reapply reapplies the patterns after a merge, stash, or other operation has left files in the wrong state, and check-rules tests whether given paths would be included.

## Cone mode and non-cone mode

Cone mode is the recommended form. You list directories rather than individual files, and git includes every file directly inside those directories plus the files at the top level of the repository. Matching is cheap because git only compares directory names, which keeps status and checkout fast on very large trees.

Non-cone mode accepts gitignore-style patterns, including negations and wildcards. It is more expressive but considerably slower on big repositories, and its rules are harder to predict. Use --no-cone only when a directory-level selection cannot describe what you need.

## When not to use it

Sparse checkout changes only which paths are written to disk. Build tools that walk the whole tree, search indexes, and ownership files still see excluded paths in the repository, so a tool that scans the directory may behave differently on a sparse clone. Check any tool that assumes every file exists.

If a directory you need is missing after a merge, run reapply rather than reinitializing. Reapply keeps the current patterns and rewrites the files to match them.

## Setting and extending a selection

Limit a checkout to the API sources and the shared documentation, then confirm the result:

```sh
git sparse-checkout set src/api docs/shared
```

Running list afterwards prints the directories git is now tracking, which is the quickest check that the selection took effect. Add another directory later with add, which leaves the first selection alone.

## Gotchas that bite later

set is destructive to the pattern list. A script that calls set with one extra directory silently drops everything else, so use add for that case.

Files outside the selection are not deleted from history and are not corrupted. They carry the skip-worktree bit, so git status treats them as intentionally absent. Editing or deleting those paths by hand leads to confusing status output.

Sparse checkout limits what is on disk, not what is fetched. Pair it with a partial clone filter when the goal is also to reduce download size.

## Checking what is included

check-rules reports whether given paths fall inside the current selection, which is the reliable way to answer that question in a script rather than reasoning about patterns by hand. In cone mode a file is included when its parent directory matches a listed entry, and files at the top level of the repository are always included. The check is cheap, so a loop over a few hundred paths is practical.

## Monorepo workflows

Teams that split a large monorepo often pick one directory per product and use set so that directory is the only one on disk. Build and test commands that assume a complete tree may fail, so run them from inside the selection. Keeping a short written list of the paths each job needs, beside its configuration, makes the selection easy to review when the layout changes.
