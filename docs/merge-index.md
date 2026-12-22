# git merge-index: running a merge helper over unmerged index entries

git merge-index works as plumbing: it finds files left in conflict in the index and hands each one to a helper program, typically git-merge-one-file, so that the helper can resolve it or report that it cannot.

## Why the index matters

When a merge stops with a conflict, Git stores each conflicting path in up to three stages inside the index: stage 1 for the common base, stage 2 for the current side, and stage 3 for the other side. The command reads those stages, not the working tree. Each unmerged path is passed to the helper along with the object names and modes of the three stages, so the helper can work from the stored versions instead of whatever is on disk at the moment. This is why the command is useful for scripted resolution in a repository where the working tree has been modified by something else.

## Synopsis and options

The general form is git merge-index followed by the name of the merge program, then either -a to process every unmerged path or a list of paths. The -o option tells the command to keep going when the helper fails on one path, rather than stopping at the first failure. The -q option silences the error that the command normally prints when a helper returns non-zero, which is handy when a script inspects the status itself. An optional double dash separates options from path names that begin with a hyphen.

Options and the program name must come before the paths. That is the usual order for plumbing commands, and it matters when a wrapper script builds the argument list in a loop.

## Example

```sh
git ls-files -u
git merge-index -o git-merge-one-file -a
git ls-files -u | wc -l
```

The first command lists every unmerged entry with its stage number and object name, which is the state the helper will see. After the second command, the final count shows how many entries remain; a non-zero result means the helper declined some paths and they still need a human decision.

## Interpreting results

A path that the helper resolves is written back to the index as a normal entry and the stages for it disappear. A path it cannot resolve keeps its unmerged stages, and in the working tree the helper may have written conflict markers. Running the command when nothing is unmerged simply does nothing and exits cleanly, so a wrapper can call it after every merge attempt without harm.

The stage numbers in the unmerged listing are the same ones ls-files prints. A path that shows stage 1 and stage 2 but no stage 3 means the other side deleted the file, and the helper has to treat that as a delete-versus-modify case rather than a content merge.

## Common mistakes

Running the command outside a merge or after a rebase has already cleaned up the index will find nothing to do, which can mislead someone who expected a resolution. Forgetting -o makes a script stop at the first hard case and leaves the rest untouched, which looks like a partial success. Finally, substituting a different helper program is valid only if that program accepts the same argument order as the standard one, because the command passes object names and modes positionally and does not check what the helper does with them.

Paths beginning with a hyphen must come after a double dash, because the command otherwise reads them as options. Names with spaces are fine as long as the shell passes them as single arguments, which the quoting rules of the calling shell control rather than Git.
