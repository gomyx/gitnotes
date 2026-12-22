# git am

`git am` applies one or more patches from a mailbox file, typically the output of `git format-patch`, and creates a commit for each patch using the author and message stored in that file.

Use it when a patch arrives as an email or as a saved series of files and you want its authorship and log message kept, rather than applied as bare changes.

## What it does

For each message in the input, `git am` extracts the commit metadata and the diff, applies the diff to the working tree and the index, and commits the result. The author name, email, and date come from the message headers, and the subject becomes the first line of the commit message.

If a patch does not apply cleanly, `git am` stops in the middle of the series and leaves the repository in a special state. Nothing is committed for the failing patch, and the resolution is done with the continuation options described below.

Plain diffs without email headers are a different case. `git am` can process them, but it takes the author from the configuration and records no original message. For diffs with no metadata, `git apply` is usually the more direct tool.

## Options people actually use

- `-3` or `--3way` falls back to a three-way merge when the patch context does not match, using the blob IDs in the patch header. It needs the base commits to exist locally.
- `-s` or `--signoff` appends a `Signed-off-by` line for the person running the command.
- `--keep-non-patch` leaves bracketed text such as `[PATCH]` in the subject instead of stripping it.
- `--continue`, `--skip`, and `--abort` manage a series that stopped on a conflict.
- `--show-current-patch` prints the patch that caused the stop, which is useful before choosing how to resolve it.

## Worked example

This example exports the last commit as a patch file, then applies it to another clone. The file name is what `format-patch` prints, and the commit keeps its original author.

```sh
# in the source clone
git format-patch -1 HEAD
# 0001-parser-handle-empty-input.patch

# in the target clone, with a clean working tree
git am 0001-parser-handle-empty-input.patch
git log -1 --format='%an <%ae>%n%s'
```

If the target has diverged, `git am` stops with a message that names the failing patch. Inspect it with `git am --show-current-patch=diff`, fix the files, stage them, and run `git am --continue`. To drop that one patch and proceed, use `git am --skip`. To return to where you began, use `git am --abort`.

## Mistakes to avoid

Running `git am` with uncommitted changes in the index is refused, and the message says so. Commit or stash first. Running it on a patch that was pasted from a web page often fails because the web page changed the whitespace; save the message as plain text before applying.

Resolving a conflict with `git add` and then forgetting `--continue` leaves the series half applied. The `git status` output names the state, so check it after every stop.

Choosing `--skip` out of impatience loses a commit silently from the series. Read the patch first.

## Where the patch files come from

Patch series produced with `git format-patch` carry a numbered file name for each commit, and the numbers set the order in which `git am` applies them. Passing a directory of such files, or the shell glob `*.patch`, applies them in that order. Applying the series out of order is refused by the patch context, not by the command, so a failed ordering shows up as a conflict on the first file that depends on an earlier one.

## Keeping authorship after a rebase

If the target branch is rebased after the patches are applied, the commits keep the original author fields. Only the committer field changes, which records who ran `git am` and when. This split is the reason the command is preferred over copying files by hand when the history matters.
