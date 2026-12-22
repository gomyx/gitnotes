# git diff-files: a plumbing view of unstaged changes

`git diff-files` is a low-level command that compares files in the working tree with their entries in the index and reports every path whose content or mode has moved away from what was staged.

## What the output looks like

By default the command prints raw diff lines rather than a readable patch. Each line starts with a colon, followed by the old mode, the new mode, the old object name, the new object name, a status letter, a tab, and the path. The object name on the working-tree side is often all zeros, because the new content has not been hashed into the object database yet. Scripts should read this format rather than trying to parse the patch form.

Because the command never consults `HEAD`, it cannot tell you what is staged. Changes that exist only in the index are invisible to it. That gap is the reason the command pairs naturally with `diff-index`, which compares a tree-ish against the index or the working tree.

## Options people actually use

Passing `-p` switches the output to a normal unified patch, which is what most people want when they are reading the command's results by eye. `--name-only` prints just the paths, and `--name-status` prints the status letter with each path, which is the simplest thing to feed to another tool. `-z` terminates each record with a NUL byte instead of a newline, so filenames containing spaces, tabs, or newlines survive intact when you pipe the output into `xargs -0` or a similar reader.

The `-q` flag asks the command to stay silent and report its answer through the exit status. It returns 1 when there are differences and 0 when there are none. That makes it a reasonable guard in a script that refuses to proceed while the index and working tree disagree.

Path arguments narrow the comparison to specific files or directories, and they are interpreted relative to the current directory. Given a path that is not in the index at all, the command simply has nothing to report for it.

## Worked example

```
$ git diff-files --name-status -z | tr '\0' '\n'
M	src/config.c
D	docs/old-notes.txt
```

Here the working tree has an edited `src/config.c` and a deleted `docs/old-notes.txt`. Both changes are unstaged. The `tr` step is only there to make the NUL-separated output readable in a terminal; a script would consume it with `read -d ''` or `xargs -0` instead.

Running `git add src/config.c` would move the first entry out of this listing, because the index would then match the file on disk. Running `git rm docs/old-notes.txt` would turn the deletion into a staged change, which also removes it from this output.

## Mistakes to avoid

A common error is assuming the command shows everything that differs from the last commit. It does not. Staged edits are excluded, so a clean `diff-files` result can coexist with a large pending commit. Use `diff-index --cached HEAD` for that question.

Another trap is forgetting that the index stores stat information. If a file's timestamp changes without its content changing, the stat cache can make Git look at the file again, and the command may report a change that is really a no-op. Running `git update-index --refresh` first clears up most of those false positives.

Do not rely on the output of `diff-files` in a branch that is in the middle of a merge. Unmerged paths appear with their own status treatment and are easy to misread as ordinary modifications.

Finally, the command is plumbing. Its output format is stable enough for scripts, but the everyday porcelain `git diff` is the better choice for interactive review.
