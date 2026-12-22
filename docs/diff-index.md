# git diff-index: comparing a tree with the index or the working tree

`git diff-index` is the plumbing command that compares a tree-ish, such as a commit or branch name, against either the index or the working tree and reports each path that differs.

## Required argument and what it compares

The command needs a tree-ish argument. In the usual case that is `HEAD`, but any commit, tag, or tree object works. Without `--cached`, the comparison runs against the working tree, and the result is affected by the index's stat cache, so an unchanged file can occasionally appear. With `--cached`, the command compares the named tree directly against the index and never examines files on disk. That second form is the reliable way to ask what is staged.

Because the argument is a tree-ish, it does not need to be the current branch. Pointing it at an older tag, or at a commit on a different branch, gives you the differences between that snapshot and what is currently staged or checked out.

## Options worth knowing

`--cached` is the option most scripts want. `-p` produces a unified patch instead of raw records, which is convenient when you are inspecting results by hand. `--name-only` and `--name-status` reduce each record to its path or to its status letter together with the path. `-z` switches record terminators to NUL bytes so unusual filenames survive a pipeline.

`--quiet` suppresses output and returns an exit status of 1 when any difference exists, which allows a quick check in a shell conditional. Path arguments after `--` restrict the comparison to particular files or directories, which keeps the output small in large repositories.

The raw output format is the same one `diff-files` uses: a colon, two modes, two object names, a status letter, a tab, and the path. In the cached form the working-tree object name is absent, because the comparison never looks at the disk.

## Worked example

```
$ git diff-index --cached --name-status HEAD
M	lib/parser.py
A	tests/test_parser_edge.py
```

This output says that compared with the latest commit, the index has a modified parser and a newly added test file. Those two entries are the staged content that a `git commit` would record. The command gives you the same answer `git diff --cached` would, but in a format that a script can consume without guessing.

If the same invocation omitted `--cached`, the command would also compare against files on disk. Any file you had edited after staging would show up as an extra entry, which is why the cached form is the right tool when the question is specifically about what will be committed.

## Mistakes to avoid

Forgetting the tree-ish argument is the most frequent error. Without it the command has nothing to compare against and prints usage information rather than differences, so scripts should always pass `HEAD` or another explicit revision.

Running the working-tree form in a script and treating every line as a real change can produce false positives. The stat cache sometimes makes an unchanged file look modified until the index is refreshed. Use `--cached` when you need certainty, or refresh the index first.

Also note that the command does not report untracked files at all. A brand new file that nobody has added is invisible here, because the index has no entry for it. Check `git status --porcelain` separately if untracked content matters.

Finally, do not mistake `diff-index` for a porcelain command. Its output is intended for tooling, and the human-oriented equivalent with the same semantics is `git diff`, which accepts the same tree-ish arguments and adds colour, context, and paging.
