# git mktree: assembling tree objects from ls-tree style lines

git mktree reads lines describing directory entries from standard input and writes a tree object that contains exactly those entries, printing the hash of the result. It is the inverse of git ls-tree for a single directory.

## Input lines

Each line holds one entry in the form that git ls-tree prints: a file mode, the object type, the object name, a tab, and then the entry name. Entries can be blobs, trees, or commit references for submodules. Because the command takes the names from the input, you can rebuild a tree after filtering or renaming entries by piping the output of ls-tree through an editing step. Entry names should not contain slashes, since each line describes a single level of the hierarchy and nested paths must be built from separate tree objects.

## Options

The -z option switches the input to NUL-terminated records, which allows entry names that contain newlines or unusual characters. The --missing option permits entries whose objects are not present in the repository, which is needed when assembling a tree before the blobs have been written. The --batch option accepts several trees in one run, separated by blank lines, and prints one object name per tree, which is much faster than calling the command repeatedly when many trees are built.

The --batch form suits rebuilding every directory of a large tree in one pass. Feed one blank-line-separated block per directory, working bottom-up, so that each subtree's object name is known before the parent block that refers to it is written.

## Example

```sh
git ls-tree HEAD docs/ | sed 's/docs\//manual\//' | git mktree
git ls-tree -r HEAD | head -3
git cat-file -t "$(git ls-tree HEAD docs/ | awk '{print $3}')"
```

The first pipeline rewrites the entry names inside a directory listing and creates a tree object from them. The remaining commands inspect the source tree, showing how the entries look before editing and confirming the type of the object that the directory named.

The sed substitution changes only the text of the entry names. The object names in the input still point at the blobs and subtrees of the original directory, so the new tree shares those objects rather than copying any file contents.

## Building a tree from scratch

To build a tree without a source listing, write the lines yourself and let the command store them. Blobs must exist before they are referenced unless --missing is used, so create them first with git hash-object -w, then list each one with mode 100644 and type blob. Remember that a subdirectory is itself a tree entry, so a nested structure needs one call per level, starting from the deepest level.

Mode values matter when a tree is rebuilt: a plain file is 100644, an executable is 100755, and a directory entry is 040000. Mixing these up silently changes permissions or turns a file into an apparent directory, so check the modes against the source listing.

## Pitfalls

The command does not recurse into directories it is given, so passing a tree name where a blob is expected, or the reverse, yields an object whose type does not match what the entry claims, and later commands will complain. Forgetting that entry names are only single path components leads to malformed trees. Finally, a tree written with --missing is not complete until the missing objects arrive, so do not publish a reference to it before the blobs are present.
