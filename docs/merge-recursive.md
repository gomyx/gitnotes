# git merge-recursive: the long-standing strategy for two-head merges

The recursive strategy performs a three-way merge between two heads and, when several merge bases exist, first merges those bases into one virtual base, which lets it handle histories that were combined more than once.

## Role in current Git

For many years recursive was the default strategy for merging two heads. Newer Git releases switched the default to ort, which replaced recursive internally and is faster on large trees, but recursive remains available and can still be selected explicitly with -s recursive. Its behavior is the reference point for much existing documentation and for scripts written in the past, so knowing how it resolves things still matters when reading old history or reproducing a merge.

A commit records only its parents and its tree, not the strategy that produced it. In a graph from an older release, a merge made with recursive looks exactly like one made with the newer default, so the strategy has to be checked in the command or the reflog rather than read from history.

## What it does

The strategy first finds the merge base or bases. With one base it performs an ordinary three-way content merge for each file. With several bases, which happens after criss-cross merges, it recursively builds a virtual base by merging those bases together, and then uses that synthetic tree as the common ancestor. Rename detection runs as part of the process, so a renamed path edited on the other side can still be combined rather than reported as a delete plus an add.

Within a rename-aware merge, a path counts as moved when its content is similar enough to a deleted path on the other side. Such a pair is matched, and the content merge runs against the new name, so edits made under the old name carry over instead of being lost as a deletion.

## Tuning with -X

Per-strategy options go after -X. The ours and theirs values pick a side for each clashing hunk while still taking non-conflicting changes from both. The ignore-space-change value tells the content merge to treat whitespace differences as equal when deciding whether two sides changed the same line. The find-renames option accepts a similarity threshold, for example find-renames=60, which lowers or raises how similar a moved file must look to be recognized as a rename.

```sh
git merge -s recursive -X ignore-space-change feature/formatting
git merge -s recursive -X find-renames=60 feature/restructure
```

The -X argument can be repeated in one command, and every value applies to the same content merge. Settings such as whitespace handling therefore affect each file the merge touches, not only the lines that prompted you to add the option, so note the full set of values in the commit message.

## Points that catch people

Using -X ours or -X theirs does not make the merge commit ignore the other side entirely; it changes only the outcome of real conflicts. A large rename-heavy merge can run slowly under recursive because rename detection compares many pairs of files, which is one reason the newer default was introduced. Passing a similarity threshold that is too low can match unrelated files and merge them together in confusing ways. Finally, when a merge fails because of unrelated histories, the answer is to add --allow-unrelated-histories deliberately, not to switch strategies in the hope that one of them will accept the input.
