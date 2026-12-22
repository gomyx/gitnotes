# git show

show prints a single object from the repository: a commit with its diff, an annotated tag with the object it points to, a tree listing, or a blob's contents.

## Objects it accepts

The argument is any revision expression that names an object. For commits, show prints the header that log prints, followed by the patch relative to the first parent. A merge commit gets a combined diff instead, which lists only the lines that differ from every parent, so conflict resolutions stand out.

For an annotated tag, show prints the tag message first and then the tagged object. A lightweight tag has no message of its own, so show goes straight to the commit it names. For a tree, show lists the entries, and for a blob it prints the raw file contents, which is the simplest way to read a file as it was at some earlier point.

## Options that change the output

--stat and --shortstat replace the patch with a per-file summary of insertions and deletions. --name-only lists only the changed paths, and --name-status adds a single-letter code such as M, A, D, or R before each path. -s (--no-patch) suppresses the diff entirely, leaving just the commit header, which is useful when you only want the author and message.

--format=<fmt> and --pretty=<fmt> accept the usual log placeholders. --abbrev-commit shortens the hash shown in the header. Because show shares its option parser with log, most log formatting flags work here too.

## Merge commits and tag messages

For a merge commit, -m makes show print a separate diff against each parent instead of the combined form, which is the view to use when you want to see what one side contributed. Passing --no-patch on an annotated tag prints only its message, a fast way to read release notes that were stored in tag annotations.

## Commands in practice

Read a file as it existed two commits before the current one, without checking anything out:

```sh
git show HEAD~2:config/defaults.yaml
```

The form is a blob lookup, written as <tree-ish>:<path>, and it writes nothing to the working tree.

## Traps in scripts

Show pages its output when the terminal is interactive. In a script, use git --no-pager show or redirect standard output, because a pager can block a non-interactive job.

A path given after a double dash restricts the diff to that path, but it does not turn show into a file reader. To print a file's contents, use the <rev>:<path> form; passing only the path shows the commit's changes to it.

A bare git show means git show HEAD. In a pipeline with an empty variable that default happens silently, so quote your arguments and confirm a revision was actually supplied.

## Choosing an output shape

When you want a predictable record of one commit, combine --name-status with a custom format so the header and the file list come out in fields you can parse. A format ending in a newline followed by the status codes works well with cut or awk. With --name-status the diff body is skipped entirely, so the command runs quickly even on commits that touch thousands of lines.

## Naming objects other than commits

show accepts an object id of any type. A tree id copied from ls-tree displays its entries directly, which lets you inspect a snapshot that no branch points to any longer. Blobs work the same way, so show is a convenient way to confirm that a stored file matches what you expect before you restore it from history.
