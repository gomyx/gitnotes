# git fast-export: writing a repository's history as a portable stream

`git fast-export` writes the commits, trees, blobs, and refs of a repository to standard output in a textual stream format, which another repository can read with `git fast-import` to reproduce the same history.

## What the stream contains

The output is a sequence of commands. Blob commands carry file content, each preceded by a mark that later commands use to refer to it. Commit commands name a ref, give author and committer lines, attach a message, and list the file changes relative to the parent. Reset and tag commands tie refs and annotated tags into the stream. Marks are short symbolic names, so the stream is compact and does not depend on the object hashes of the source repository.

Because the format is text with explicit lengths for data blocks, it survives transport through pipes, files, and archives without any special handling. That is the main reason the command is used for migrations, repository splitting, and tooling that rewrites history.

## Selecting what to export

By default the command exports only the revisions you name on its command line. Naming a branch exports that branch's history, and naming several exports the union of their histories. The `--all` option exports every ref, while `--branches` and `--tags` limit the selection to local branches or to tags. Forgetting `--all` is the most common reason an export is missing refs.

The `--full-tree` option emits every file in each commit rather than only the changes, which makes the stream larger but easier to inspect. `--no-data` writes commit structure without file contents, which is useful when you only need the shape of the history. `--anonymize` replaces names, emails, and messages with placeholders, so a history can be shared for debugging without exposing authorship details.

For incremental work, `--export-marks=<file>` saves the mark table and `--import-marks=<file>` restores it, letting a later export continue where the previous one stopped. `--signed-tags=<mode>` controls how signed tags are handled, with options to strip signatures or warn about them.

## Worked example

```
$ git -C ~/src/legacy fast-export --all --export-marks=/tmp/marks.txt \
    | (mkdir -p ~/src/imported && cd ~/src/imported && git init -q && git fast-import --export-marks=/tmp/imp.txt)
```

The first command walks every ref in the legacy repository and writes the stream. The parenthesised group creates an empty target repository and reads the stream into it. The export marks file records what was written, which will matter if you later run an incremental update.

## Mistakes to avoid

Running the export without naming any refs produces an empty stream, and the target looks as though the import worked. Check the target's refs before declaring success.

Expecting identical commit hashes is a mistake. Hashes depend on committer timestamps, parent relationships, and the exact serialisation, and fast-import rebuilds objects, so the new repository will usually have different object names even when the content matches.

Do not treat an anonymised stream as a backup. The point of `--anonymize` is to hide information, and the resulting history cannot be used to restore the original repository.

Finally, watch out for references that point at objects not included in the selection. Export only what you need, and read the warnings the command prints on standard error, since they often explain a missing ref.
