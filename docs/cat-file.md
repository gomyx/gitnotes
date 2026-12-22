# Inspecting raw objects with git cat-file

`git cat-file` is a plumbing command that reads objects straight from the object store by name. Porcelain commands format objects for people; this one prints what is stored, which makes it the right tool for scripts and for checking what a repository really contains.

## Object names

Any argument that resolves to an object works. A full or abbreviated hash is the most direct form. Revision syntax also resolves, so `HEAD:README.md` names the blob that README.md has at HEAD, and `HEAD^{tree}` names the root tree of the current commit. The braces form peels a tag or commit down to the object type you ask for, which lets you reach a tree from a commit in one step.

## Querying without printing content

Three flags answer questions about an object. `-t` prints its type, which is one of blob, tree, commit, or tag. `-s` prints its size in bytes. `-e` sets the exit status to zero when the object exists and nonzero otherwise, with no output, which makes it suitable for conditionals.

```sh
git cat-file -t HEAD:src/config.h
git cat-file -s HEAD:src/config.h
git cat-file -e 9f2c01a && echo present
```

The first line reports the type of the file at that path, which is `blob`. The second reports its size. The third tests existence without printing anything, a common pattern in hook scripts that must not produce noise.

## Printing content

`-p` pretty-prints an object according to its type. For a blob it writes the raw bytes, for a tree it lists entries, and for a commit or tag it shows the headers and message. Pair it with a revision to read a file as it stood in a given commit, without touching the working tree.

## Batch mode

For many lookups, `--batch` reads object names from standard input and writes results in one stream. `--batch-check` reports only type and size, and `--batch-command` accepts a small set of commands on each line. A custom output format can be supplied after the flag. Batch mode avoids starting a new process per object, which matters in loops over thousands of entries.

## Walking trees without a checkout

A tree object lists its entries with a mode, a type, an object name, and a path. To see what a directory contains without touching the working tree, `git cat-file -p HEAD:src` prints those entries. Each entry's type says whether to descend further, so a short shell loop can walk a repository's layout using only the object store.

## Reading blobs safely

Printing a blob with `-p` writes its exact bytes. When the content may be binary, redirect it to a file or pipe it through a tool that handles that data, rather than pasting the output into a terminal. Combining `-s` with `-p` lets you check the size before printing a large file, since a multi-gigabyte blob would otherwise flood the output.

## Mistakes to avoid

Do not read `-p` output on a binary blob into a terminal without thinking. It writes the raw bytes, which can disrupt the display. Redirect it to a file instead.

Do not confuse a tree name with a path. `HEAD:src` names the tree for that directory, so check the result with `-t` when unsure.

Do not assume `-e` distinguishes a missing object from a corrupt one. It reports presence only. A corrupt object that is still listed will pass the check.

Do not rely on `--use-mailmap` in plumbing scripts that must be stable across machines. The mapping depends on local configuration, so the output of the same command can differ between two developers' checkouts.
