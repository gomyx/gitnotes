# git name-rev: turning a commit id into a name relative to the refs

git name-rev takes a commit and searches the references in the repository for a name that describes how to reach it, printing something like a branch or tag followed by a count of first-parent steps, so that an opaque hash becomes readable.

## How names are chosen

The command walks backward from each reference and records the shortest description it finds for the target commit. A commit at the tip of a branch gets the branch name. A commit reached from a tag by stepping back gets the tag name followed by a tilde and a number of steps along the first parent, or a caret and a parent number when the path goes through a merge. Because the search uses references, the answer depends on which refs exist; a commit that no reference reaches gets no name unless you ask for one.

Names come from the refs that exist at the moment the command runs. The same commit can print a different name after a branch is renamed, pushed, or deleted, so a script that stores the output should store the commit id alongside it.

## Options

By default, tags are ignored and only branch names are considered. The --tags option includes tags in the search, which usually gives more stable names for release commits. The --refs option accepts a pattern that restricts which references are used, which is helpful when a repository has thousands of short-lived topic branches that clutter the output. The --all option prints a name for every object passed as an argument, including the ones that cannot be named. The --always option falls back to an abbreviated object name when no reference reaches the commit, and --no-undefined makes the command fail instead of printing an undefined marker.

## Examples

```sh
git name-rev 3f9c2d1
git name-rev --tags --name-only 3f9c2d1
git name-rev --refs='refs/heads/release/*' --always HEAD
git log --format=%H -5 | git name-rev --stdin
```

The first command gives the default description. The second prints only the name, which suits a shell variable. The third limits the search to release branches and falls back to the abbreviated id, and the last annotates a stream of hashes read from standard input.

Annotating a log is a common use. Piping abbreviated hashes from a range into the stdin form gives each one a readable name, which makes a long series of backports easier to follow in a review.

## Reading the output

The name is a description of a path rather than an identity. The same commit can be described by different names at different times as branches come and go, and the count after a tilde is not the number of commits between the commit and the tip in every case, since merges are traversed through their first parent only for the tilde form. For a precise distance, use git rev-list with a range instead.

When a commit is reachable from several references, the command prefers the description it scores as best. A release tag can therefore be hidden behind a branch name unless --tags is given, which is worth checking when output looks surprising.

## Pitfalls

Using the output as a stable identifier in a script is a mistake, because names change when references change. Forgetting that the command skips tags by default can make a release commit appear as an ordinary branch ancestor. Finally, on a repository with a large number of references, an unrestricted search can be slow, and the --refs pattern is the simplest way to narrow the work.
