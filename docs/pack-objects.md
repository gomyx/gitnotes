# Producing packfiles with pack-objects

`git pack-objects` is the plumbing command that writes packfiles from a list of object names read on standard input, and most people meet it only indirectly through `git repack` or `git gc`, which call it on their behalf.

## Input and output

The command reads object names, one per line, unless you ask it to read revisions instead. With `--stdout` it writes the packfile to standard output, and without that flag it expects a base name and creates `base-name.pack` together with a matching index file. Standard output is convenient for piping a pack into another process or onto a network connection, while the base-name form is what the higher-level tools use when they manage a repository's pack directory.

Because the command is plumbing, its output is meant to be consumed by other programs rather than read by people. The pack it writes contains exactly the objects you listed, plus whatever delta bases are needed to make them compact.

## Options

`--revs` switches the input from object names to revision arguments, so you can write `main~20..main` and let the command expand that range itself. `--all` packs everything reachable from every ref. `--window=<n>` sets how many candidate objects are examined when searching for delta bases, and `--depth=<n>` caps the length of a delta chain, which trades read speed against size. `--threads=<n>` controls parallel delta search, and `--progress` prints a status line that helps when the job is long.

`--delta-base-offset` stores deltas with offsets rather than object names, which produces smaller packs. Readers older than about git 1.4.4 cannot use that encoding, so leave it off when the pack must travel to very old software.

## Worked example

The following writes a pack containing only the objects introduced by the last twenty commits on `main`, and then indexes it so that it can be read as a pack in its own right:

```shell
git rev-list --objects main~20..main | git pack-objects --stdout --depth=50 > /tmp/recent.pack
git index-pack /tmp/recent.pack
```

The `rev-list` step prints the objects reachable from the new commits, and `pack-objects` gathers them into the pack. Indexing afterwards produces the `.idx` file that makes the pack usable by the object database. Keep the output outside the repository's own pack directory so that nothing else picks it up by accident.

## When to leave it alone

For ordinary maintenance, `git repack -a -d` or `git gc` is almost always the right call, because those commands also update the pack directory and clean up what they replace. Calling `pack-objects` by hand makes sense when you are building a transfer bundle, seeding a test fixture, or experimenting with delta settings on a copy of a repository. Writing a pack with `--stdout` produces no index, so a pack created this way must be indexed before git will read it, and a pack whose object list was incomplete will fail the index step rather than quietly losing data.

The `--unpacked` option forms the pack only from objects that are not already stored in some other pack, which is the basis of incremental transfers. The result is smaller than a full pack and can look incomplete to someone who expected every object reachable from the input. Check the object count against what you expected before sending the pack anywhere.

Output bytes are not a reliable fingerprint. Thread count, window size, and the order of the input can all change delta choices, so two runs on identical input may produce different files. When you need to verify a transfer, compare the object list or run `git index-pack` on the received file and check the result, rather than comparing checksums of the pack file itself.
