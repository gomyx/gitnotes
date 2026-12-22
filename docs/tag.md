# git tag

tag creates, lists, verifies, and deletes named references under refs/tags. It marks a particular commit as a release point or other milestone that should not drift.

## Lightweight and annotated tags

A lightweight tag is just a ref that points straight at a commit. An annotated tag is a separate object that records a tagger, a date, a message, and the target commit, and it can carry a signature. Pass -a to create one, or -m or -F, which also imply an annotated tag. Annotated tags suit releases because the message explains the tag, and git describe prefers them when naming a commit.

-s signs the tag with your configured key, and -u with a key identifier chooses one. -v verifies an existing signed tag, running the signature check and printing the result.

## Listing and filtering

With no arguments, tag lists the names in sorted order. Pattern arguments filter with shell-style globs, so git tag -l 'v2.*' shows only the 2.x line. -n prints the first lines of each annotation beside the name. --sort orders output by a field such as version:refname, which sorts version numbers correctly rather than as plain text. --points-at restricts the list to tags that refer to a given object, which answers which release a commit belongs to.

## Ordering and describing

git describe names a commit relative to the nearest tag, and it prefers annotated tags unless --tags is passed. Creating annotated tags for releases therefore keeps describe output predictable. The sort keys differ: --sort=version:refname puts 2.10 after 2.9, while a plain text sort does not.

## Creating and listing

Create an annotated release tag from the current commit and push only that tag:

```sh
git tag -a v2.5.0 -m "Release 2.5.0: retry budget and config loader"
git push origin v2.5.0
```

Pushing a single named tag is safer than --tags, which uploads every local tag, including accidental ones.

## Hazards with published tags

Moving a tag with -f rewrites a name that others may already have fetched. Their clones keep the old target until they fetch with force, so a moved release tag causes confusion. Prefer a new version number over repointing a published tag.

Deleting a local tag with -d does not remove it from the remote. Run git push origin --delete with the tag name as well, or the remote keeps advertising a tag you thought was gone.

An annotated tag on an unpushed commit is only as durable as the branch containing that commit. If the branch is later rebased away, the tag still points at the old commit. That is intended, but nothing else in the history explains why it exists.

## Signing and verification

Signed tags need a key the signing tool can reach, and git tag -s fails with a message when no key is configured. Verification with -v checks the signature against keys in your keyring, so a tag from an unknown signer reports an error even when it is intact. Treat -v output as a statement about who signed the object, not as a judgment about the code.

## Deleting and recreating safely

To retract a tag that was never published, delete it locally with -d and create it again. Once a tag has been pushed, a new version number is the cleaner correction, because recreating a published name forces every consumer to notice the change. Running the list with -n before deleting shows what each annotation says.

## Tag names

Tag names follow the same rules as branch names, so spaces and certain punctuation are rejected. A version prefix such as v is a convention rather than a requirement. A consistent scheme keeps the sort and glob filters predictable, because a stray tag without the prefix would sort among the real releases.
