# git get-tar-commit-id

git get-tar-commit-id reads a tar stream from standard input and prints the commit identifier that git archive embedded in the stream's global header.

## Where the identifier lives

A tar file has no native field for version control metadata, so git archive relies on the pax extended header format. It writes a global header whose comment entry holds the full object name of the commit that was archived. The helper looks at that single value and nothing else. It does not list the archive's members, verify checksums, or consult any repository, so the number it prints is whatever the archiver recorded when the file was created.

## Running it

Pipe an archive straight into the helper to skip the intermediate file:

```
git archive --format=tar HEAD | git get-tar-commit-id
```

The output is one line holding the 40-character hexadecimal ID, printed in full rather than abbreviated. Keep the stream uncompressed. The helper reads raw tar bytes, so a .tar.gz has to be decompressed first, for example with gzip -dc, before anything reaches its standard input.

## Where it earns its place

Release tooling often receives a source tarball with no .git directory beside it. There is then no repository to ask about versions, and the embedded comment is the only trace of which commit produced the files. A build script can call the helper, capture the result in a shell variable, and write it into a generated version file. The same approach works for a tarball fetched from a hosting service, provided that archive came out of git archive and was not repacked by another tool along the way.

## Pitfalls

Several failures look alike from the terminal. A plain tar made with tar -c on a directory carries no comment header, so the helper has nothing to report. A zip file is not a tar stream at all, and the helper will complain about its contents. An archive produced from a tree that predates the header format may lack the value too. In each case the sensible reaction is to treat the missing ID as unknown rather than guessing one from file timestamps.

A subtler mistake is reading the result as proof that the files still match that commit. Someone could edit or repack an archive after it was created, and the header would still name the original commit. Treat the ID as a label supplied by the archiver. If you need stronger assurance, compare file hashes against the commit's tree.

## Length and format of the result

The identifier is the full object name, so its width depends on the repository's object format. A SHA-1 repository yields 40 hexadecimal digits, while a SHA-256 repository yields 64. A script that checks the output should accept either length rather than hard-coding one. A value of unexpected length usually means the input was not produced by git archive, or that the stream was cut short before the header was read.

## Failures inside a pipeline

In the one-line form, a failure in the archive step is easy to miss. A shell pipeline reports only the exit status of its last command unless the shell is told otherwise, so the helper's success can hide an archive that never ran. Enable pipefail in shells that support it, so that a failed archive stops the script instead of letting an empty value flow into a version file.

## Quick reference

- The command accepts no arguments and no options.
- It reads standard input only; there is no file argument to pass.
- Its output is the commit ID and nothing else, which makes capturing it in a script simple.
