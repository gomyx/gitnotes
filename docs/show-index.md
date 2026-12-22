# git show-index

show-index is a low-level reader that takes a pack index file on standard input and prints the objects it lists, one per line, with their offsets inside the matching pack.

## Where its input comes from

Git stores each packfile beside an index file that maps object names to byte offsets. The index ends in .idx and sits next to the .pack file under .git/objects/pack/. show-index parses only that index, so it never opens the pack data itself. That makes it a fast way to see what a pack contains, but it cannot confirm that the pack bytes match what the index claims.

Because it reads standard input, you redirect the index into it rather than naming it as an argument. Passing the .pack file by mistake produces a format error, which is the most common first failure.

## Output format

Each output line gives the offset of an object in the pack, followed by the object name. Version 2 index files also carry a checksum for each entry, which show-index prints in parentheses. Lines appear in the order the index stores them, sorted by object name rather than by position in the pack, so sort on the first column when you want the physical layout.

--object-format selects the hash algorithm used to read the index. Repositories that use sha1 need no option, while a sha256 repository needs the matching value, otherwise the object names have the wrong length and parsing fails partway through.

## Relation to other pack tools

Three commands read the same files from different angles. verify-pack walks the pack contents and checks them against the index, so it is the right check after a copy. index-pack builds an index for an existing pack and runs when a transfer delivers a pack without one. show-index only prints the index table, so a clean run tells you the index parsed and nothing about the bytes behind it.

## Commands to try

List the first few objects of one pack, ordered by where they sit in the file:

```sh
git show-index < .git/objects/pack/pack-1a2b3c.idx | sort -n | head -5
```

The sort uses the leading offset column, which is what the physical layout depends on.

## Misreadings

Do not treat show-index as a verification tool. Use git verify-pack or git fsck to confirm that a pack is intact and that its objects decode, since those commands read the pack contents.

Do not point it at a loose object or a bare .pack file. The tool expects the index layout exactly, and a mismatched input produces a parsing error that looks like corruption even when the repository is healthy.

The offsets refer to the paired .pack file. If you rename one member of the pair, or copy only the index to another machine, the numbers stay plausible in the text output while meaning nothing.

## Working with several packs

A repository often holds several packs at once, each with a matching index, and the pack directory shows them as pairs of files sharing a base name. Run show-index once per index file, since each run reads only its own input. Totals across packs are sums of the per-index counts, and they are accurate only when the packs do not overlap. An object stored in two packs appears in both listings, so the combined figure can exceed the number of distinct objects.

## Cross-checking an object name

The object name in the output is the full hexadecimal id, which cat-file accepts directly. Passing one name to cat-file with -t confirms its type. That check is useful when you suspect an index was built from a different pack than the one on disk.
