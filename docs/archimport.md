# The git archimport command

`git archimport` is a legacy importer that reads a GNU Arch repository and produces a Git history from its patchsets. GNU Arch itself is little used today, so this command matters mainly when you are reading an old archive or migrating a project that still lives in one.

## What it does

The importer walks an Arch archive branch, turns each patchset into a commit, and records the author and log message that Arch stored. The result is an ordinary Git branch you can inspect with `git log`, `git blame`, and the rest of the toolset. Nothing is written back to the Arch archive. The import is one-way, so the Arch side remains the original record.

## Invocation

The synopsis takes one or more arguments of the form `repository/arch-branch`. Each named branch is imported into a Git ref. A typical invocation names a single branch and runs from a directory that already holds an empty or fresh Git repository:

```sh
git init converted && cd converted
git archimport example.org--archive/project--main--1.0
```

The importer needs the Arch client tools available on the path and an accessible archive. Its own help text, printed by `git archimport -h`, lists the flags supported by your installed build. Those flags differ between versions, so consult that output rather than copying flags from older documentation.

## Practical notes

Run the import in a scratch clone first. Arch histories often contain merge structure that the importer approximates, and a first run reveals whether the resulting graph is acceptable before you commit to it as the new home of the project.

Expect the import to be slow on long histories, and budget disk space for the temporary working area the importer uses.

Where author names matter for later `git shortlog` output, prepare a `.mailmap` file in the converted repository so that old identifiers collapse to current names.

## Preparing the target repository

Start from a fresh repository with no commits and no remotes you need to keep. Write down the archive name and the date of the import in a file you commit yourself once the run finishes, so the conversion can be audited later. Leave the original Arch archive untouched and read-only, so the import can be repeated against the same source when a discrepancy turns up. Comparing the imported tip with the archive's latest patchset is the simplest correctness check.

Keep the converted repository private until the import is signed off. Once people commit to the converted branch, a re-run of the importer can no longer serve as a check, which is the main reason to verify before publishing.

## Mistakes to avoid

Do not treat the imported branch as a complete mirror of a multi-branch Arch project. Each archive branch is imported separately, so cross-branch merges that Arch recorded may not appear as merges in Git. Verify the branches you care about individually.

Do not import into a repository that already contains unrelated history on the same ref name. The importer appends to the ref it is given, and mixing two histories produces a graph that is hard to unwind.

Do not rely on the importer for ongoing synchronization. Running it again later on a changed archive is not a dependable way to keep two systems aligned.

For new conversions from other systems, prefer `git fast-import` or a tool written for the source system. Archimport is kept for compatibility, and its behavior on unusual Arch metadata is less well exercised than the mainstream paths.
