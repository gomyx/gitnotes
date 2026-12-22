# Recovering history from the reflog

The reflog is a local journal recording where each ref pointed over time, and `git reflog` is the command that reads it, making it the usual route back from an accidental reset, a deleted branch, or a rebase that went wrong.

## What the journal records

Every time a ref moves, git appends an entry naming the old value, the new value, and a short description of the operation that caused the change. Commits, checkouts, resets, rebases, merges, and pulls all leave entries. The journal is kept separately for each ref, so `HEAD` has its own history that records every branch switch, and each branch keeps a record of its own tip. Because the journal is written at the moment of each change, it preserves commits that no branch points to any longer.

The reflog lives only in your local repository. Nothing about it is pushed or fetched, so a colleague cannot recover your lost commit from their copy, and you cannot recover theirs from yours.

## Reading it

Running `git reflog` with no arguments prints the journal for `HEAD`, newest entry first, each line showing an abbreviated commit ID, the position as `HEAD@{n}`, and the operation that produced it. The position syntax is useful in its own right, because `HEAD@{3}` names the commit `HEAD` pointed at three moves ago. Pass a different ref name to see another branch's history, and add `-n` to limit the output when the journal is long.

The entries are plain names for commits, so any command that accepts a revision accepts them. You can show a commit, diff against it, or create a branch that points at it without first looking up its hash.

## Worked example

Suppose you ran `git reset --hard` and discovered that a commit you needed has vanished from the branch. The commit is still in the journal, so you can find it and save it under a name:

```shell
git reflog -n 5
git branch recovered HEAD@{2}
```

Check the first command's output carefully before choosing the position, because the numbers shift every time you move the branch. Once the branch exists, the commit is reachable again and will survive normal cleanup, and you can merge or cherry-pick from it as needed.

## Expiry and cleanup

Entries do not last forever. By default, entries pointing at commits still reachable from a branch expire after ninety days, and entries pointing at unreachable commits expire after thirty. These periods are set through the `gc.reflogExpire` and `gc.reflogExpireUnreachable` configuration keys, and they are enforced when garbage collection runs. Raise them if you want a longer recovery window on a machine where disk space is not a concern.

Commands such as `git reflog expire --expire=now --all` remove entries immediately, and once they are gone the commits they named may be pruned as well. Avoid running such commands unless you are certain no recovery will be needed. Before any risky cleanup, create a branch or tag at the tip you care about, since a named ref is never subject to reflog expiry.

The journal is also useful for understanding what happened to a branch, not only for recovery. Reading it from the top tells you when a rebase started, how many times a branch was reset, and whether a merge went in as planned. Each line names the operation, so the journal works as a narrative of local activity, which helps when you need to reconstruct a sequence of edits for a colleague.

Two cases deserve caution. A reflog records only the local updates a ref has seen, so a branch received fresh from a remote may have a short journal that begins at the fetch. And a reflog is not a backup. Losing the repository directory loses the journal with everything else, so anything valuable should also be pushed, archived with `git bundle`, or given a branch name before you rely on the journal as the safety net.
