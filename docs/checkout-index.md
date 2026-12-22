# Exporting index entries with git checkout-index

`git checkout-index` copies files out of the index into the working tree or into another directory. It reads staged content rather than HEAD, which makes it the tool for exporting exactly what is staged, including the stage numbers that appear during a conflicted merge.

## Index versus HEAD

Most checkout work reads from a commit, but `checkout-index` reads whatever the index currently holds. Staged edits that have not been committed are exported, and unstaged edits in the working tree are ignored. That difference is the reason to use it: when you need the content you have staged, rather than the content of the last commit, this command gives it to you without a commit in between.

## Selecting files

Pass paths to restore specific files, or use `-a` to write every file the index knows about. `--stdin` reads the path list from standard input, and `-z` makes the separator NUL, which handles names containing spaces or newlines. A path that already exists in the working tree is skipped unless you add `-f`, and that default protects local edits from being overwritten by accident.

```sh
git checkout-index -a --prefix=export/
```

The trailing slash in the prefix ensures that files land under the `export/` directory. Because the copy goes into a new location, existing files in the working tree are not touched, and no force flag is needed.

## Exporting to another location

The `--prefix` option is the common case for exports. Every written path receives the prefix, so the result is a self-contained directory that can be archived, diffed, or handed to a build step. Combined with `-a`, it produces a snapshot of the staged tree in one command, which suits release staging and reproducible packaging.

The `--temp` flag writes each file to a temporary name and prints the mapping on standard output. Scripts use this to get content they can process without disturbing any path in the working tree.

## Conflicted merges

During an unresolved merge the index holds up to three versions of a conflicted path, one per stage: stage 1 is the common ancestor, stage 2 is ours, and stage 3 is theirs. The `--stage` option selects one of them. `--stage=all` writes each stage to its own file, which is the quickest way to compare the sides of a conflict outside your editor.

## Previewing an export

Use `-n` with `-a` to list the paths that would be written without creating anything. Adding `-q` silences notices about existing files, which leaves a clean preview. The `-u` option updates stat information in the index for the files it writes, which keeps later status runs fast after a large export.

## Interaction with the working tree

Existing files are left alone unless `-f` is given, and a file written by the command gets fresh stat data only when `-u` is passed. Paths the index does not know are never created. To extract a single file into a scratch location without choosing a final name, pair `--temp` with the path, then read the mapping it prints.

## Mistakes to avoid

Do not forget that the index may differ from HEAD. Exporting after a partial `git add` gives a tree that matches neither the last commit nor your working files, which is sometimes exactly what you want and sometimes a surprise.

Do not use `-f` without checking what it will overwrite. It replaces existing files in the working tree, including the edits you have not committed.

Do not expect `checkout-index` to create directories for paths it skips. Use `-n` when you want to test which files would be written without changing anything.

Do not depend on the output of `--temp` ordering. Read the mapping it prints rather than assuming a particular sequence.
