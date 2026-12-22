# git describe: naming a commit by its nearest reachable tag

Git describe produces a readable name for a commit by counting the commits that sit after the closest tag it can reach and appending an abbreviated hash, which makes build output and release notes easier to place in history.

## Output format

When a tag is found, the result has three parts separated by hyphens: the tag name, the number of commits since that tag, and the letter g followed by the abbreviated hash of the commit itself. A tag exactly on the commit produces the bare tag name, unless the long option forces the full three-part form. The abbreviation length defaults to a value that grows with the repository, and the `--abbrev` option sets it explicitly, with zero meaning the bare tag when the commit is exactly tagged.

```sh
git describe --tags --long --dirty
# v2.3.1-14-g9ac0be7-dirty
```

## Choosing which tags count

By default only annotated tags are considered, which means lightweight tags are invisible to the command unless you pass the tags option. The `--match` option takes a glob pattern and restricts the search to tag names that fit it, which is useful in a repository that mixes release tags with unrelated markers. The `--exclude` option works the other way, and both options can be repeated. The `--first-parent` option follows only the first parent at each merge, which yields a name that reflects the mainline of a branch rather than a side branch.

## Fallbacks when no tag exists

A repository with no reachable tag produces an error unless you ask for a fallback. The `--always` option tells the command to print the abbreviated hash in that case, which keeps scripted builds from failing on a new repository. The output then has no tag component at all, so a parser must handle both shapes. Using the always option together with the long form gives a consistent layout when the tag is absent.

## Dirty trees and exact matches

The `--dirty` option appends a suffix when tracked files differ from the commit, which marks a build made from uncommitted changes. The `--broken` option goes further and marks the output when the working tree is broken, which is rarely needed in practice. The `--exact-match` option refuses to describe a commit that is not itself tagged, and that makes it a convenient guard for release scripts that must not run on an arbitrary commit.

## Using it in scripts

Build scripts commonly store the description in a version string. A safer pattern is to combine the exact-match form with a fallback, so that a tagged release produces a clean version and an untagged commit produces a clearly marked development version. Avoid parsing the output with assumptions about the number of hyphens in tag names, because a tag that itself contains a hyphen makes a naive split misleading. Reading the count from the end of the string and the hash from the final component is more reliable.

## The reverse question

Describe answers "what is the nearest tag to this commit". The related question "which tag first contains this commit" is answered by a different command with the contains option, which is the usual tool for tracing when a fix reached a release. Keep the two questions separate in your head, because describe depends on the commit's ancestors while the reverse lookup depends on the tags' ancestors.

The --candidates option sets how many tags the search examines before it stops, and its default limit is ten. A repository with a dense cluster of tags close to the commit may need a larger value to find the nearest one, while a larger value costs more time on very large histories.
