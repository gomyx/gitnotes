# git rev-list: listing the commits reachable from a set of revisions
rev-list walks the commit graph from the revisions you name and prints the identifiers of every commit it reaches, which makes it the plumbing behind git log and a common building block in scripts.
Its output is one object name per line, unformatted unless you ask for a format, so it suits pipelines well. The sections below cover revision syntax, counting and filtering flags, left and right comparisons, and a worked set of commands.

## Revision syntax
A bare revision includes that commit and everything it reaches. A caret before a revision excludes it and its ancestors, so the form A..B lists commits reachable from B but not from A. The three-dot form A...B lists commits reachable from either side but not both, which is the symmetric difference. --all starts the walk from every reference, and --branches or --tags narrow it to one kind.

## Counting and filtering
--count prints a number in place of the list, which is cheap for asking how far a branch has moved. --max-count=<n> stops after n commits. --no-merges drops merge commits, and --merges keeps only them. --first-parent follows only the first parent at each merge, which matches how a branch looks from its own point of view. --author and --since filter by metadata, and --reverse prints the oldest commit first.

## Left and right comparison
With --left-right and a symmetric range, each output line is prefixed with a symbol that says which side of the range the commit came from. Combined with --count, the two numbers tell you how far each side is ahead of the other, which is the usual way to measure divergence between a local branch and its upstream.

## Worked example
Measure how far the current branch is ahead of its upstream, compare two branches in both directions, then list recent non-merge commits in a compact form:

```sh
git rev-list --count origin/main..HEAD
git rev-list --left-right --count main...topic
git rev-list --oneline --no-merges HEAD~20..HEAD
```

The first command prints a single number. The second prints two numbers separated by a tab: commits only on the left side, then commits only on the right. The third prints short names for the commits in the last twenty steps, skipping merges.

## Scripting notes
The default output is full object names, which are stable and safe to feed to other commands. --objects adds the trees and blobs reachable from the commits, which is the input that tools measuring repository size usually want. The command reads from standard input when given --stdin, so the list of starting points can come from another program.

## Mistakes to avoid
- Using A..B when the question is about divergence on both sides. The three-dot form answers that question; the two-dot form does not.
- Forgetting that --count with --left-right is not the same as a plain count. The output then has two values, and a script that expects one will misread it.
- Assuming --first-parent changes which commits exist. It changes only which parents the walk follows.
- Piping the output into a loop that runs one command per commit in a large history without a limit, which is slow for no benefit.
- Reading the order as chronological by default. Commits are listed in reverse chronological order unless another ordering flag is given.

When a range is larger than expected, add --count before the list to confirm the size, then remove the count to see the commits themselves.
