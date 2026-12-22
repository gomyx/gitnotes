# git merge-recursive-ours: the recursive strategy with conflicts settled toward your side

The recursive-ours form is the recursive merge strategy with the ours option applied, which keeps every non-conflicting change from both branches and resolves only the regions where the two sides touched the same lines in favor of the branch you are on.

## How the name maps to commands

There is no separate program with this name in current Git. The behavior comes from combining two things you choose on the command line: the recursive strategy, selected with -s recursive, and the ours tuning value, passed with -X ours. Writing the pair together is the standard way to ask for this result, and it is the form that should appear in scripts and runbooks.

Because the ours value is a tuning option, it can also be passed through git pull with the strategy-option flag, which forwards it to the merge that pull performs. Check that path before relying on this behavior inside automation, since a fetch followed by a merge is easy to mistake for a plain merge in a shell history.

## What changes compared with plain recursive

In an ordinary recursive merge, a conflicting hunk stops the operation and leaves markers for a person to resolve. With the ours value, the same hunk is decided automatically using the content from the current branch, and the merge completes. Hunks where only the other branch changed still arrive, and so do files added or deleted on that side. The option therefore lets a merge finish, but the trail of overridden text exists only in the merge commit's diff, not in any marker left behind.

Binary files cannot be split into hunks, so when both sides change a binary, the ours value has nothing to work with. Resolve such a path explicitly with git checkout --ours on that file and stage the result, rather than assuming the strategy handled it.

## Worked illustration

```sh
git switch release/2.4
git merge -s recursive -X ours origin/main
git show --stat HEAD
```

Suppose main rewrote the header of a shared file while release/2.4 also changed one line of that header. The merge keeps the release line in that hunk, and it keeps main's new functions further down the same file because those did not conflict. The stat output lists the files that came in from main, so you can confirm that every file you expected was touched.

## Decision points

Choose this form if the branch you are on is the authority for disputed lines and you still want the rest of the other branch's work. It suits a release branch that must carry a few local fixes while periodically absorbing mainline changes. It is the wrong choice when the disputed lines are the very reason you are merging, since the change you wanted will be silently dropped in the conflicted places. Review the stat output and the diff of the merge commit against the first parent before you push, because a clean exit gives no sign of which hunks were decided automatically.

Record in the commit message which paths you expected the current side to win. A later reader can then tell an intended override from an accident, and can compare the merge commit against the first parent to confirm the outcome.

A script that runs this merge unattended should log the paths that differ from the first parent once the merge completes. Automatic decisions then leave an audit trail a person can read later, which matters when a release branch is audited after the fact.
