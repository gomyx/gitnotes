# git merge-file: three-way merge of two files outside a repository index

git merge-file runs a three-way text merge on three plain files, writing the result over the first one, and it works without any branch, commit, or index involved.

## Arguments and result

The command takes three file names in a fixed order: the current version, the common base, and the other version. Its job is to take the changes that the other version made relative to the base and apply them to the current file. The current file is rewritten in place unless you ask for standard output, and the exit status reports the number of conflicts, so a status of zero means the merge was clean. Conflicts are marked with the usual angle-bracket markers, and the labels shown on those markers can be set with -L, which accepts up to three occurrences, one for each input in order.

The in-place default and the exit status interact, so a script that captures standard output should still inspect the status before replacing the destination. A conflicted result is written out in full with its markers, and copying it over the original without checking the count carries those markers into the repository.

## Useful options

The -p option writes the merged result to standard output and leaves the current file untouched, which is the safer choice when you want to inspect the result first. The -q option suppresses the warning about conflicts, which is helpful in scripts that read the exit status instead. For conflict regions, --ours keeps the current side, --theirs keeps the other side, and --union keeps both in sequence. The --diff3 option adds the base text inside each conflict block, and the --zdiff3 option trims shared lines at the edges of the conflict to make the block smaller. The --marker-size option changes the length of the marker lines when your content already contains lines that look like markers.

The command never consults a repository, so it works on any three files, including generated artifacts in a build directory. That makes it useful in scripts and editors that need a three-way text merge with no version control present.

## Example

```sh
cp config.new work.txt
git merge-file -p -L ours -L base -L theirs work.txt config.base config.theirs > merged.txt
echo "conflicts reported: $?"
```

This keeps the working copy untouched and writes the combined text to merged.txt, while the status line shows whether any conflict regions remain. Labels are given in the same order as the three files, so the first -L names the current file and the last names the other version.

## Cautions

Because the command edits the first file in place by default, running it on a file that has uncommitted edits you care about can be destructive if you forget the -p option. It also does not know about binary files; it is meant for text, and line endings in the three inputs should match or the result will show every line as changed. The merge is purely textual and has no notion of renames or moved code, so a function that was relocated in one version will usually produce a conflict rather than being followed. Finally, the base must really be the common ancestor of the two sides; a base taken from the wrong revision produces a merge that looks plausible but drops or duplicates edits.

The labels given with -L change only the text on the markers. They do not alter how the merge is computed, so a mislabelled marker is a cosmetic problem, but it can still send a reviewer to the wrong side of a conflict.
