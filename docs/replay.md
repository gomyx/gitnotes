# git replay: reapplying commits onto a new base inside the object store
git replay takes a range of commits and reapplies them onto a different base, doing all the work in the object database so the working tree and index are never touched.
It is the server-friendly relative of rebase: it prints the ref updates it would make and leaves the decision to the caller. The sections below cover that output model, the options available in current releases, a worked pipeline, and the points where the result needs checking.

## Output is a list of ref updates
Instead of moving a branch itself, git replay writes update-ref style instructions to standard output, one per branch whose tip changes. Nothing is changed until those instructions are fed to a command that applies them. Because the caller holds the final step, the same result can be inspected, logged, or applied elsewhere.

This design means a failed or conflicting replay leaves no half-finished state in the checkout, which is the main reason to prefer it on machines that serve many users.

## Options
The command is marked experimental in recent releases, and its interface has changed between versions. The option most people need is --onto, which names the new base. The revision range given after it selects the commits to carry across, written in the usual old..new form. Run `git replay -h` on your installed version before writing scripts, since flags for advancing branches have been added and renamed in the same period.

## Worked example
Replay a topic branch onto the current tip of the main branch, then apply the resulting ref updates in one step:

```sh
git fetch origin
git replay --onto origin/main origin/main..topic | git update-ref --stdin
```

Before applying, it is worth looking at the proposed result. Running the replay without the pipe prints each update, and a log restricted to the replayed range, `git log --oneline origin/main..topic`, still shows the old branch because nothing has moved yet. That output is the baseline to compare against after the update.

Keep in mind that the replay writes new commit objects but changes no existing ones. An aborted run therefore leaves only unreferenced objects behind, and a later garbage collection removes them.

## Checking the result
After applying the updates, compare the new tip with the old one. Differences in content should be limited to the rebased base, and a diff of the two tips should show only changes that were already present in the topic branch. Run the test suite on the new tip before pushing, because a clean replay can still produce code that fails.

If a replay stops with a conflict or refuses the range, nothing has been written to the repository. Adjust the range, fix the base, and try again.

## Mistakes to avoid
- Piping the output straight into update-ref without reading it. A wrong --onto target moves the branch to an unexpected place.
- Assuming it behaves like interactive rebase. It cannot edit, squash or reorder commits; it only moves them.
- Forgetting that the old tip is still reachable through the reflog and any remote-tracking ref, so the old state is recoverable if needed.
- Using a range that includes merge commits without checking the replay result, since merge handling is the part most likely to differ from what you expect.
- Scripting against an experimental interface without pinning the Git version your automation runs on.

For a reversible flow, record the current tip first with `git rev-parse topic` and keep that object name, so a later reset can return the branch to it.
