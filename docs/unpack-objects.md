# git unpack-objects

unpack-objects reads a packfile stream from standard input and writes each object it contains as an individual loose object in the repository. Git uses it to handle small incoming transfers.

## When git uses it

When a fetch or push delivers only a few objects, storing them as loose files is cheaper than keeping a pack that holds a handful of entries. The fetch and receive-pack programs choose between the two paths based on the object count, controlled by the fetch.unpackLimit and transfer.unpackLimit settings. Above the threshold a pack is kept; below it the stream is unpacked with this command.

The input is the pack stream format, meaning the bytes a pack-objects process writes to standard output, not a .pack file from .git/objects/pack. Generate the input with pack-objects when you are unsure what you have.

## Reading the stream

A pack stream begins with a header that states how many objects follow, and unpack-objects uses that count to know when it is done. If the stream is cut short, the count and the data disagree, which makes a truncated transfer fail rather than leave a partial repository. Object types are stored inside the stream, so the command needs no hints about what it is unpacking.

## Options

-n performs a dry run: it reads and validates the stream without writing objects, a useful check before a large write. -q suppresses progress output. -r enables recovery mode, which keeps going past objects that fail to parse so the valid ones are still stored; without it, the first bad object stops the run. --strict checks each object more rigorously and rejects tree and commit objects that break the expected format.

## A dry run

Verify that a stream is well formed without writing anything to the object store:

```sh
git pack-objects --stdout --revs <<'EOF' | git unpack-objects -n
HEAD
^origin/main
EOF
```

The pack-objects side writes the objects reachable from HEAD but not from origin/main. The unpack side with -n confirms the stream parses and reports a problem if it does not, leaving the repository unchanged.

## Hazards

Writing loose objects without -n adds files under .git/objects subdirectories, and these go away only at garbage collection. Running it casually in a busy repository can raise the loose object count enough to slow later operations until a repack runs.

Recovery mode can hide corruption. A clean exit does not prove the stream was complete, so run git fsck on the result when the source is not trusted.

Do not use the command as a general import tool. Fast-import and clone are the supported routes for bringing in outside history, and both handle deltas and refs that this command ignores.

## Comparing with fast-import

fast-import reads a textual stream of commands rather than packed objects, and it is the tool for building history from another source. unpack-objects expects binary pack data and writes objects, but it never updates a ref, so it cannot create a branch or tag by itself. Pair it with an explicit update-ref call when you need a name for what it wrote.

## Counting loose objects

git count-objects reports how many loose objects and packs a repository holds, which shows whether an unpack run added noticeable clutter. Its verbose form adds disk usage. Run it before and after a large unpack, and repack when the loose count grows beyond what the repository needs.

## Exit status

A clean exit means the stream parsed and, without -n, that the objects were written. Scripts should test the exit code rather than the output, because -q silences the progress lines. After a failure the objects already stored stay in place, which is harmless because loose objects are content addressed.
