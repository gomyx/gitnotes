# git rm: removing tracked paths from the index and, by default, the working tree
git rm deletes paths from the index so that the next commit stops recording them, and unless told otherwise it also removes the files from the working tree.
It refuses to remove a file that has staged or unstaged changes, which protects work that has not been saved anywhere else. The sections below cover index-only removal, directories and patterns, the safety checks and their override, a dry run, and an example.

## Index-only removal
--cached removes the entries from the index and leaves the files on disk. This is the usual way to start tracking a file that should be ignored, such as a local configuration file that was committed by mistake. Afterward the file still exists locally, but Git no longer records it.

Adding the path to the ignore file in the same change keeps it from being added again by a later broad add.

## Directories and patterns
Naming a directory requires -r, so the command does not remove a whole tree by accident. Quoted glob patterns are expanded by Git against the index, which matches tracked paths only. Untracked files that match the pattern are never touched.

## Safety checks
The command stops when a target has changes that are not yet committed, either staged or in the working tree relative to the index. The message names the file and the reason. -f overrides that check, and the change is then permanent for any local edits in those files, so use it only after confirming those edits are not needed.

## Dry runs
-n reports which files would be removed without removing anything, which is the safest first step for a pattern. --ignore-unmatch makes the command succeed when a path is not tracked, which helps in scripts that run over a list that may contain stale names.

## Worked example
Preview a removal of a build directory, stop tracking a local environment file while keeping it on disk, then record the change:

```sh
git rm -n -r build/
git rm --cached -r .env.local
git commit -m "Stop tracking local environment file"
```

The dry run lists what would be deleted from the index and the working tree. The second command removes the environment file from the index only, so the local copy survives. The commit records the change for everyone who pulls.

## Relationship to the working tree
Without --cached, the removed files are deleted from disk as well as from the index. A file with unstaged edits blocks the removal, as described above. Submodules and symbolic links follow their own rules, so check the result with git status before committing.

## Staging without committing
The removal is staged immediately. Until a commit records it, the change can still be undone with git restore --staged --worktree --source=HEAD -- <path>, which brings back both the index entry and the file. That leaves a short window to review the deletions with git diff --cached --name-only before anything becomes part of history.

## Mistakes to avoid
- Removing a file with --cached and forgetting to ignore it. The next git add of the directory brings it straight back.
- Using -f without reviewing the uncommitted changes it discards.
- Expecting rm to erase the file from history. Earlier commits keep the content, so a secret that was committed needs a history rewrite tool, not rm.
- Omitting -r for a directory and then reading the error as a mistake in the path.
- Running a pattern without -n first, which can match more tracked files than the name suggested.

After a removal, `git status --short` should show the deleted paths as staged deletions, and `git ls-files` should no longer list them.
