# git merge-subtree: joining a project into a directory of another project

The subtree strategy merges a separate project into a subdirectory of the current one, shifting the incoming tree under a chosen path so that its files line up with the directory instead of the repository root.

## Why a shift is needed

A normal merge assumes both sides have the same layout. When a library's repository has its files at the top level but your project keeps that library under vendor/library, a plain merge would try to place each file at the root and report a mess of additions and conflicts. The subtree strategy solves this by moving the other tree before the three-way comparison, so the library's files are compared against the matching files under the chosen path. The move is applied only for that merge, and your repository does not gain any extra directory level in the other project's history.

## Options

The -Xsubtree option takes a path. With a path given, the incoming tree is shifted to that location. Without a path, Git tries to detect the shift automatically by comparing the two trees, which works when the layout difference is simple but may guess wrong on unusual layouts. When the two histories share no commits, which is common for a freshly added external project, --allow-unrelated-histories must be passed as well.

A vendored project sometimes has a top-level directory whose name matches one of yours. Automatic detection can then pick the wrong shift, so an explicit path removes that guesswork and makes the command behave the same way on every run.

## Example

```sh
git remote add -f library ../library-src
git merge -s subtree --allow-unrelated-histories library/main
git merge -s subtree -Xsubtree=vendor/library --no-edit library/main
```

The first merge joins the two histories and relies on automatic shift detection. The second shows the explicit form, which is safer when the library's directory layout is not obvious. Once a subtree merge has been recorded, later updates can use the same command, and the shift path must match the one used originally, otherwise the next merge will treat the directory as a deletion and a new addition.

## Keeping it manageable

Subtree merges keep the external history inside your repository, which makes blame and bisect cross the boundary, but it also means every update to the library lands in your history as its own merge. Some teams keep the library in a separate directory of commits and merge only tagged releases, which limits how much unrelated churn enters the main branch. Record the shift path in the merge message, because the next person to update the library will need it and the path is not otherwise written anywhere obvious.

## Mistakes

Forgetting the shift path on a later update is the most common failure, and it usually produces a merge that appears to delete the whole library and re-add it. Running the strategy between two projects that really should be separate, such as two applications that happen to share a file name, merges unrelated code into one tree that is hard to separate later. Finally, the strategy does not manage the external project's build or dependency setup, so the vendored code may still need its own steps after a merge succeeds.

The strategy does not undo a merge. Removing a vendored directory later is a separate change that must be committed on its own, so decide the shift path before the first merge to keep the history readable.
