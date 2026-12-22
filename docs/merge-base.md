# git merge-base: finding the commit where two histories split

git merge-base prints the best common ancestor of two or more commits, which is the point from which a three-way merge or a rebase should measure divergence.

## Output and exit status

By default the command prints one object name, the single best merge base. If several candidates are equally good, it prints only one of them, which is why the --all option exists. When no common ancestor exists, the command exits with status 1 and prints nothing, so scripts should check the status rather than assume output. Names passed on the command line can be branches, tags, or any commit-ish expression.

Arguments are resolved before any ancestry is computed, so a misspelled branch name fails with a fatal error rather than an empty answer. That distinction matters in scripts that treat status 1 as no common history, because a typo should never look like unrelated histories.

## Options

The --all flag prints every best common ancestor, one per line, which matters on repositories with criss-cross merges where the answer is not unique. The --octopus flag computes the set of bases for combining more than two commits. --independent takes a list of commits and prints the subset that is not reachable from any of the others, which is useful for finding the real tips in a list of topic branches. The --is-ancestor flag does not print anything; it exits 0 when the first commit is an ancestor of the second and 1 otherwise. The --fork-point flag consults the reflog of a reference to find where a branch was created from an upstream, and it can recover a base that a plain computation would miss after the upstream was rewritten.

The --octopus flag computes the best common ancestors across all supplied commits, in preparation for an n-way octopus merge, so its output describes a set of candidates for the whole group rather than a pairwise answer. Without it, the command reasons only about pairs, and passing three or more commits without the flag produces a single base for the first two plus the rest treated the same way.

## Examples

```sh
git merge-base main feature/search
git merge-base --all main feature/search
git merge-base --is-ancestor v2.4.0 HEAD && echo "tag is included"
git merge-base --independent topic-a topic-b topic-c
git merge-base --fork-point origin/main topic-a
```

The first command prints a complete hash, and feeding that hash into git diff or git log with a range such as base..feature/search shows exactly what the branch added since it split.

## Where people get caught

Using the merge base of a branch and its upstream is only meaningful if both still refer to the same history. After a force push on the upstream, the plain merge base can point at a commit that is no longer on the remote, which is the situation --fork-point was designed to handle. Another frequent mistake is passing the arguments in the wrong order when using --is-ancestor, since the test asks whether the first argument is contained in the second. Finally, scripts that capture the output with command substitution should guard against the empty-output case, because a missing common ancestor produces no text and an exit status that a plain assignment will silently ignore.

The fork-point search reads the reflog of the upstream reference, and reflog entries expire on a schedule. On an old clone the lookup can fall back to the plain answer, so run the command soon after the upstream change if the fork point matters for a rebase.
