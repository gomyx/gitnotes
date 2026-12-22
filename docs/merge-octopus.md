# git merge-octopus: the strategy for combining three or more branch heads at once

The octopus merge strategy joins three or more branch heads into the current branch in a single merge commit, and it refuses to proceed whenever the combination would need a manual conflict resolution.

## Naming and availability

The name refers to the octopus strategy. Current documentation presents it as a value passed to git merge with the -s option, so the working form is git merge -s octopus followed by the list of heads. The old helper name, git merge-octopus, belonged to an earlier implementation, and scripts should not depend on it directly. If you see it in an old script, replace the call with the strategy form and test the result on a copy.

Trying the strategy in a throwaway clone first costs little and shows quickly whether the topics are independent in practice. Run it there, read the log, and only then repeat the same command on the real integration branch.

## When it applies

A normal two-head merge uses the default strategy, which can resolve conflicts with three-way logic. Octopus cannot. It is intended for topic branches that touch unrelated parts of a project and can therefore be combined without any hunk overlapping. Merging several topic branches into an integration branch is the typical case, because each one brings its own history and the result has one commit with several parents instead of a chain of small merges.

## Example

```sh
git switch integration
git merge -s octopus topic/logging topic/metrics topic/cache-warmup
git log --oneline --graph -6
```

If all three topics are clean against one another, the command creates one merge commit whose parents include each tip. If any pair conflicts, the command exits without leaving a partial result in the index, and you need to merge that pair with the default strategy to see the conflict.

## Limits

The octopus strategy takes none of the tuning values the default strategy supports, so flags such as ours or theirs for conflict hunks have no effect here. It also does not offer a way to finish a merge once it has stopped with a conflict, because it never reaches that state. A workaround is to merge the branches in pairs with the default strategy, resolve the conflicts there, and then combine the results. That approach produces more commits but keeps every decision visible.

Because the strategy cannot pause partway through a conflict, the exit status after the command returns is the whole signal. A nonzero status means no merge commit was recorded, and the topics should then be tried in pairs to find the one that clashes. Keeping the list to three or four heads per integration makes that search short.

## Common mistakes

Choosing octopus for two heads simply makes the operation a regular merge with a different name, which is harmless but pointless. Choosing it for branches that overlap in one file usually fails at the first clash, and people sometimes read that failure as a bug. Finally, a history with many parents is harder to bisect and to revert cleanly, so teams that combine topics this way tend to keep the topics short-lived.

The parents of the resulting commit follow the order the names were typed. Listing the topics in the same order each time keeps successive integration commits comparable when you read the log later.

Blame output also gets harder to read on an integration commit, since one commit now answers for several topics at once, so keep a note of which topic introduced each hunk.
