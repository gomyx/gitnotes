# git merge-ours: recording a merge while keeping your own tree

The ours strategy records a merge commit that joins another branch into history but discards every content change from that branch, so the resulting tree is exactly the tree of the branch you were on.

## Strategy, not a separate command

The name refers to a merge strategy, which you select with git merge -s ours. Current documentation describes it as one of the strategies that git merge accepts, not as a standalone subcommand, so write scripts against the -s form. The strategy is deliberately blunt: it does not look at the other side's changes when computing the result. It only needs to know that the other tip is a commit, and it then makes a commit with both as parents.

## What it is for

The usual reason is to mark a branch as integrated without bringing its content in. Suppose a long-lived branch was superseded by a rewrite, and the old branch still contains work that the team has decided to drop. Merging it with the ours strategy tells later merges and branch listings that the history is connected, so the old tip stops appearing as unmerged. Another use is to reconcile two histories that were created independently when one side should win completely, such as a generated branch that must never alter the mainline tree.

Teams also use it when a branch was replaced by a rewritten history and the old tip must stop appearing as unmerged. The effect is limited to recording ancestry; it does not restore, verify, or compare any content from the replaced line.

## Example

```sh
git switch main
git merge -s ours --no-edit legacy/2019-refactor
git diff --stat HEAD~1 HEAD
git log --oneline --graph -3
```

The diff command prints nothing, because the tree did not change. The log shows a merge commit whose second parent is the legacy tip.

The default message names the branch but not the decision. Editing it to say why the content was dropped is worth the extra minute, because the message is the only durable record of the choice.

## Distinguishing it from similar options

The ours strategy is not the same as passing -X ours to the recursive strategy. The -X form still merges the non-conflicting changes from the other side and resolves only the clashing hunks, siding with your branch. The strategy form takes nothing from the other side at all. Confusing the two is the most common error with this strategy, and it usually shows up later as missing changes that someone expected to arrive.

## Cautions

Because later merges treat the other branch as already integrated, any commit made on it after this point will be considered merged only in the sense that its ancestry is recorded; its content still will not show up on your branch. If you actually want those later commits, you must merge again with a normal strategy or cherry-pick them. It also leaves no record in the tree of why content was dropped, so the commit message should say which branch was intentionally ignored and why. Finally, keep this out of repositories where other people rely on the mainline to contain every change, since the note of what was skipped lives only in the message and the graph.

Someone reading the history later sees a merge commit whose tree matches its first parent, which can look like a no-op. Naming the skipped branch tip and the reason in the commit message lets that reader reconstruct the decision without searching old discussions.
