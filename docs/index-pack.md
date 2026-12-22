# git index-pack

index-pack reads a packfile and writes the matching index, the lookup table that lets git locate any object inside the pack by its name without scanning the whole file.

## What the index holds

A pack stores many objects back to back, often compressed against one another. The index records each object's name alongside its byte offset within the pack, sorted by name so that a binary search can find it quickly. The index also records a checksum of the pack it describes, so a mismatch between the two files can be detected when the pair is verified. Git will not use a pack that lacks a matching index, so a pack copied across a machine boundary is useless until its index has been rebuilt. This command does that rebuilding, and it can also verify what it reads while doing so.

## Thin packs and standard input

Packs sent over the network are sometimes thin, meaning they store some objects as deltas against bases that the receiver already holds. Such a pack cannot be indexed on its own. The --fix-thin option appends the missing bases so the result becomes self-contained. That option only makes sense with --stdin, which tells the command to read the pack from standard input. In that form the pack file name is optional.

## Verification and safety switches

The --verify option checks an existing pack and index pair rather than creating one, confirming that the index agrees with the data. The --strict option tightens the checks applied to objects, and --fsck-objects enables the same validation that the consistency checker runs, with optional severity overrides. Use the stricter forms when the pack comes from an untrusted source. The --keep option drops a .keep marker beside the pack so that garbage collection leaves it alone, which is useful while a transfer is being finished.

## Example

The next line rebuilds an index under a new name for a pack in the working directory, printing progress as it goes:

```
git index-pack -v -o copy.idx copy.pack
```

The -o flag chooses the index file name, which must correspond to the pack's data file for git to pair the two later. Verbose progress lists counts of objects as they are processed, so a long run remains observable.

## Keeping a pack from collection

The --keep option creates a .keep file beside the pack, and an optional message given with --keep=<msg> is written into that file. While the marker exists, repacking leaves the pack alone. Remove the marker once the objects are reachable from a ref, otherwise the pack may survive longer than intended. This suits a long import that must finish before anything else reorganizes the object database.

## Pitfalls

Mismatched names are the first source of confusion. A pack and its index must share a base name in the same directory, and an index written under an arbitrary name is ignored by commands that look for packs automatically. Either name the pair consistently or move both files together.

A thin pack given without --stdin and --fix-thin fails with an error about missing objects. The error is accurate, and the cure is to combine the flags rather than to edit the pack by hand.

Finally, indexing is not a substitute for checking provenance. A pack with a valid index can still contain objects that a sender chose to include. Verify the source before trusting the contents, and use --strict when the material came from a place you do not control.
