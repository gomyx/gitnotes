# git mv: renaming or relocating tracked files through the index

git mv moves or renames files that Git already tracks, updating the working tree and the index together so that the next commit records the change as a rename rather than as an unrelated deletion and addition.

## What it changes

The command performs the same filesystem operation as the shell move and then stages the new path while removing the old one from the index. Nothing is committed. The change shows up in git status as a renamed entry, and git diff --cached displays it, so you can review the rename before recording it. Because the change is only staged, undoing it before a commit is a matter of moving the file back or running git reset on the affected paths.

## Forms

Given one source and a destination that does not exist, the command renames the file. Given several sources and an existing directory as the last argument, it moves each source into that directory. Directories can be moved the same way, and every tracked file beneath them is staged under the new prefix. The destination must not already exist unless you pass -f, which allows overwriting, so the default behavior protects files that a careless name could clobber.

When several sources are given, the destination must be an existing directory, because the command cannot tell whether a single target name was intended. Create the directory first, or move the sources one at a time.

## Options

The -f option forces a move onto an existing destination. The -k option skips sources that would cause an error rather than stopping the whole command, which is useful when moving a set of files where some are untracked or ignored. The -n option performs a dry run and lists what would happen without changing anything. The -v option prints each rename as it is carried out.

```sh
git mv -n src/util/*.c src/common/
git mv -v src/util/strings.c src/common/strings.c
git status --short
```

The dry run prints the planned moves first, so you can check the list before committing to them. The verbose move then shows each rename as it happens, and the status output confirms the staged result.

If the destination already exists as a directory, the command moves the source into it instead of replacing it, and -f does not change that rule. Check the destination path before forcing anything, because a forced move onto a name that you thought was free can still land in an unexpected place.

## Case-only renames

On file systems that ignore letter case, renaming a file so that only its capitalization changes can silently do nothing, because the old and new names refer to the same entry. The usual workaround is two moves, first to a temporary name with a different spelling and then to the final name. This keeps the index in step with the change and avoids a commit that Git records as no change at all.

## Pitfalls

An untracked file cannot be moved with this command, since the index has no entry for it; use the shell move and then add the file. Moving a file out of a directory that a build still references leaves a broken path until the references are updated, and the command does not edit those references. Finally, staging a rename does not stage edits you made to the file's contents, so review git diff for those separately before committing.

git status reports the change as a rename only when the contents are similar enough for Git's rename detection. A heavily edited file moved in the same step may show up as a removal paired with a new file, even though you moved it with this command.
