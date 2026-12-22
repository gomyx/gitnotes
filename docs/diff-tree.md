# git diff-tree: comparing tree objects without a working directory

`git diff-tree` compares one or two tree objects, usually taken from commits, and prints the paths that differ, without ever reading the working tree or the index.

## Argument forms

Passing a single commit makes the command compare that commit against its parents. Because it is a plumbing command, the output begins with the commit's object name on its own line unless you suppress it. For a merge commit, the default is to show the difference against the first parent only. Passing two tree-ish arguments compares those two trees directly, in the order given, so `git diff-tree A B` describes how to turn A into B.

The `--root` option matters for the initial commit. Without it, a root commit has no parent to compare against and produces no output. Adding `--root` makes the command treat the commit's contents as added relative to an empty tree.

The `--stdin` option lets the command read a list of commit identifiers from standard input, one per line. That is how higher-level tools batch many commits through one process.

## Options people reach for

`-r` recurses into subdirectories. Without it the command reports only the top-level entries that changed, so a change deep in a directory shows up as a changed subtree rather than the file itself. Most scripts want `-r` for that reason.

`--name-only` prints just the paths, and `--name-status` adds the status letter. `-p` emits a unified patch. `--no-commit-id` removes the leading object-name line so the output is easier to parse. `-s` (also spelled `--no-patch`) suppresses all diff output, which turns the command into a quick way to check whether a commit has a parent to compare against.

`-z` terminates records with NUL bytes, which keeps unusual filenames intact across a pipeline.

## Worked example

```
$ git diff-tree -r --no-commit-id --name-status -z HEAD~2 HEAD | tr '\0' '\n'
M	app/main.go
A	app/router_test.go
D	app/legacy.go
```

The command compares the tree of the commit two steps back with the tree of `HEAD`. Because `-r` is present, changes inside `app/` appear as files, not as the directory itself. The `--no-commit-id` flag removes the header line, so the output contains only the three records. The `tr` at the end is only for readability in a terminal.

Swapping the two arguments would reverse each status letter: an addition would become a deletion and vice versa. That symmetry is useful when you need the direction of change for a changelog generator.

## Reading the raw records

Each record begins with a colon, then the old and new file modes written as six-digit octal values such as `100644` for an ordinary file and `120000` for a symbolic link. Two object names and a status letter follow. When rename or copy detection is enabled, the status carries a similarity score and the record holds two paths, so the field count varies. Scripts should take the path from the portion after the tab rather than counting whitespace-separated columns.

## Mistakes to avoid

Leaving out `-r` is the most common surprise. The output looks plausible, lists directories, and quietly hides the files a reviewer actually wants to see.

Expecting a root commit to produce output without `--root` is another trap. The command is silent for a root commit by default, which can look like a bug if you did not know about the option.

Remember that a single-commit invocation on a merge compares against the first parent only. If you need the changes from another parent, pass the two trees explicitly rather than relying on the default.

Finally, the command reads only object data. Uncommitted edits in the working tree are invisible to it, so use `diff-index` or `diff-files` when staged or unstaged state is the question.
