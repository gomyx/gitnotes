# Finding a regression with git bisect

`git bisect` runs a binary search across commit history to identify the single commit that introduced a fault. You mark one revision as broken and one as working, and the command checks out midpoints until only one suspect remains.

## The basic loop

Start the session, supply a bad revision and a known good one, then answer each checkout as you test it. Each `good` or `bad` answer narrows the range roughly in half, so a few hundred commits need only about nine steps.

```sh
git bisect start
git bisect bad HEAD
git bisect good v3.1.0
# test the checked-out revision, then mark it
git bisect bad
git bisect good
git bisect reset
```

`git bisect reset` returns the working tree to the branch you started from. Forgetting it leaves you on a detached commit, which is the most common way to lose track of where you were.

## Automating the test

If a script can decide pass or fail, hand it over with `git bisect run`. The script's exit status drives the search: 0 marks the revision good, 125 means the revision cannot be tested and should be skipped, and any value from 1 through 127 other than 125 marks it bad. Values of 128 and above abort the run, which is useful when a required tool is missing.

Start the session with `git bisect start HEAD v3.1.0`, then hand the test to `git bisect run sh -c 'make -s && ./tests/regress_parser.sh'`, which performs the whole search unattended.

A test that fails to compile should exit 125 rather than 1, or the search will blame commits that merely do not build. Keep the script self-contained and deterministic; a flaky test sends the search to the wrong half of history.

## Narrowing the scope

Options passed to `start` shape the search. `--first-parent` follows only the mainline through merge commits, which matches how most teams think about a release branch. Pathspecs after `--` restrict the search to commits touching those paths, which speeds things up in large monorepos. The `--no-checkout` flag records the bisect state without moving the working tree, useful when you want to inspect the next candidate manually.

Custom terms make the labels clearer when the question is not about correctness. `git bisect start --term-old=fast --term-new=slow` lets you bisect a performance drop and still read the output naturally.

## Reading the final report

When the search finishes, Git prints the first bad commit with its header and a diffstat. Read that commit with `git show` before drawing conclusions, because bisect identifies where the failure begins but not the exact line responsible. If the test was flaky, the answer may land on any commit in a range that happens to show the symptom; tightening the test and running the search again is the remedy.

## Checking the starting range

Before starting, confirm that the known good revision passes and the bad one fails with the same test. A quick manual run on each endpoint costs little and catches a mislabeled range immediately. Bisect reports how many revisions remain after each step together with an estimate of the steps left, which gives a sense of progress during a long search.

## Mistakes to avoid

Verify that the bad revision really is bad and the good one really is good before trusting the result. Mislabeling an endpoint sends the search to a boundary that never changes.

Do not mark a commit good or bad when you did not actually run the test on it. Guesses compound, and the final answer can be a commit that is innocent.

Do not run bisect with uncommitted changes in place. Checkout will refuse or carry your edits into unrelated revisions. Stash them first.

After finding the culprit, run `git bisect reset` before doing anything else, then inspect the commit with `git show`.
