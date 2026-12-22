# git unpack-file

unpack-file writes the contents of one blob to a new temporary file and prints the name of that file. Scripts and older merge helpers use it to read a stored version of a file from the object database.

## Input and output

The only argument is a blob id, which you can obtain from a tree-ish expression such as HEAD:README.md through rev-parse, or from the blob column of ls-tree. The command writes the raw bytes of that blob, not a diff and not a commit, into a file created in the current directory. The name is chosen to be unique, and standard output carries that name, so a caller captures it and reads the content from there.

Because the file lands in the working directory, running the command where you cannot write is an error, and running it inside the repository adds clutter to the checkout.

## Where it was used

The three-way merge machinery once needed separate base, ours, and theirs versions of a file as separate files on disk, and unpack-file supplied those copies. Current merges handle this internally, so you rarely need the command yourself. It survives as a small, dependable utility for shell work that wants a stored version without touching the index or the checkout.

## Reading a stored version

Extract the version of a configuration file from the previous commit, compare it, then remove the copy:

```sh
blob=$(git rev-parse HEAD~1:config/app.toml)
tmp=$(git unpack-file "$blob")
diff "$tmp" config/app.toml
rm -f "$tmp"
```

The final rm is required, because the command does not clean up after itself.

## Limits of the copy

The output is a plain copy with no attributes applied. Smudge filters, line-ending conversion, and text checks from .gitattributes do not run, so a file that git would normally convert on checkout can differ from the working copy in ways that are not real changes.

Each call creates a new file, so a loop fills the directory quickly. Remove files as you go.

## Cleaning up

Run the command from a scratch directory dedicated to the purpose, then delete that directory when finished. A subshell keeps the directory change local: enter the scratch path inside parentheses, call the command, and let the subshell exit. If you only need to read the contents, git show with a <rev>:<path> argument is simpler and writes nothing to disk.

## Interaction with merge drivers

Custom merge drivers receive three temporary file paths from git and write their result back to the ours file. unpack-file reproduces that arrangement for a stored blob, so a driver test can prepare the base version exactly as the merge machinery would see it. The files it creates are not covered by any ignore rule, so keep them out of version control.

## Choosing a blob

A commit id is not a blob id, so passing one produces an error about the object type. Use a path expression with a tree-ish, as in <rev>:<path>, which names the blob the path held at that revision. A blob id copied from the output of ls-tree -r works as well, and it saves repeating the path when you already have the id.

## Verifying the contents

Compare the stored copy with the expected file using cmp rather than diff when the content may be binary, since cmp reports only whether the bytes match and where they first differ. Blob ids from git hash-object provide another check, because hashing the expected file should reproduce the id you passed in.

## Temporary file names

The name the command prints is generated uniquely, so two calls for the same blob produce two separate files rather than overwriting one. Capture the output in a variable instead of rebuilding the name, since the generated part is not predictable. Delete each copy after use so a long loop does not leave a trail of identical files behind.
