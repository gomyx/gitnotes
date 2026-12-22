# git merge: joining one line of history into another

git merge combines the history of one or more commits into the current branch, creating a merge commit when the histories have diverged and simply moving the branch pointer when they have not.

## What a merge records

A merge commit has two or more parents. The first parent is the commit that was checked out when you ran the command, and the remaining parents are the commits you named. The tree of the merge commit is the result of a three-way comparison between the two tips and their best common ancestor. Because the parents are recorded, later history walks can tell that both lines were combined, which is what lets Git skip work the next time the same branches meet.

If the current branch is already an ancestor of the other tip, git merge does not create a commit at all unless --no-ff is given; the branch pointer simply advances. The --ff-only flag is built around that case, since it turns an unexpected divergence into an error instead of a surprise merge commit.

## Flags worth knowing

The --no-ff flag forces a merge commit even when a fast-forward would be possible, which keeps a visible record that a topic branch was integrated. The --ff-only flag does the opposite: it refuses to proceed unless the branch can move forward without a new commit. --squash stages the combined changes without recording any parent link, so you commit them yourself later. --no-commit performs the merge and stops before committing, giving you a chance to inspect or amend the result. The -m option sets the message for the merge commit, and --no-edit accepts the generated message without opening an editor.

Strategy selection uses -s, and per-strategy tuning uses -X. The --autostash flag stashes local changes before the merge and reapplies them afterward. --allow-unrelated-histories is needed when the two sides share no ancestor, which often happens after importing a project into a repository.

## Worked example

```sh
git switch -c feature/parser
echo "parse v2" > parser.txt
git add parser.txt
git commit -m "Add parser v2"
git switch main
git merge --no-ff feature/parser -m "Merge feature/parser"
git log --oneline --graph -4
```

The --no-ff flag here keeps the topic branch visible in the graph even though main could have moved forward without a new commit.

## Handling conflicts

If both sides edited the same region, the merge stops and leaves conflict markers inside each file that conflicts, and the index holds the unmerged stages. Edit the files, stage them with git add, and then run git merge --continue, or use git merge --abort to return to the state before the merge started. Running git merge --quit leaves the conflicts in place but forgets the in-progress merge, which is occasionally useful but easy to misread.

While a merge is in progress, Git records the incoming tip in MERGE_HEAD and the prepared message in MERGE_MSG, and git status reports the state so you can see which branch is being merged. Those files are what git merge --continue reads when it finishes, which is why deleting them by hand leaves the repository half-merged.

## Pitfalls

Merging with uncommitted changes that touch the same files will be refused, so commit or stash first. Merging a branch into itself or into a stale copy of a remote branch produces an unnecessary commit, so fetch and then merge the remote-tracking branch. Using --squash and then running a second merge of the same branch will not find the earlier merge as an ancestor, so the second merge can reapply changes you already have.
