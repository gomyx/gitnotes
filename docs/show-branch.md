# git show-branch

show-branch draws a compact text table that lines up several branch heads against their shared history, so you can see at a glance which branch has commits the others lack.

## What the table shows

Each branch you name, or every local branch when you pass -a, gets its own column. The top rows list branch names in brackets, and each commit row is marked in the columns it is reachable from. A commit that is the tip of a branch carries that branch's bracketed name; commits reached through a branch's history carry notation for their distance from the tip.

Commits are printed in reverse chronological order by default. The subject line follows the markers, so each row is a horizontal slice through history with a mark in every branch that contains that commit.

## Options people actually use

-a (--all) includes local branches and -r (--remotes) includes remote-tracking branches; combining them shows both sets. --current adds the branch you are on as an extra column, which helps when it is not otherwise named on the command line.

--more=<n> prints n commits beyond the common ancestor, while --list prints only the branch headers. --independent reports the branch heads that are not reachable from any other head you named, and --merge-base prints the best common ancestor of the named heads. --topo-order and --date-order control row sorting; --no-name removes the bracketed names and --sha1-name replaces them with abbreviated hashes.

## Ancestry notation

The bracketed names use the same suffixes that rev-parse accepts. A caret selects a parent, so [topic^2] names the second parent of a merge on the topic branch. A tilde counts first-parent steps, so [topic~3] is three steps back along the straight-line history. A row labeled with a caret usually sits on the far side of a merge, while a row labeled only with a tilde sits on the main line of its branch.

## Two invocations

Compare a feature branch and the release branch against main, including the current branch:

```sh
git show-branch --current main feature/retry release/2.3
```

To ask only which heads are not contained in the others, add --independent to the same line.

The second form is the quicker check for whether a branch has been fully merged into its peers before you delete it.

## Where the table misleads

Output width grows with the number of columns, so naming many branches produces lines that wrap badly in a narrow terminal. Narrow the list to the heads you care about instead of using -a in a crowded repository.

The tool is read-only and does not say whether a merge would conflict. A branch absent from the table has not necessarily been merged elsewhere, since a rebase can produce the same change under a different hash.

Do not parse the default output in scripts. The layout is meant for people reading a terminal. For machine-readable ancestry questions, use merge-base with --is-ancestor, which reports its answer through the exit status.

## Reading the markers

With three named heads, a typical table has three columns of markers, and a commit contained in two of them shows marks in both. Read each row from left to right: a mark under a branch name means that branch contains the commit. A bracketed name appears on the row that is the tip of that branch, so a row with a name in one column and nothing else marked is the newest commit of that line.

## Keeping the table small

Name only the heads you need, and reach for --list when you want the branch headers without any commit rows. A narrow terminal wraps long rows badly, so a screen-friendly view is usually two or three heads at a time.
