# Comparing two versions of a series with range-diff

`git range-diff` lines up the commits of two revision ranges and reports how each commit changed between them, which makes it the usual way to review a rebased or amended patch series without reading every diff in full.

## Argument forms

The three-argument form takes a shared base followed by two tips, as in `git range-diff <base> <old> <new>`. Git computes the commits reachable from each tip but not from the base, pairs them up, and compares each pair. The two-range form accepts two complete ranges, such as `<rev1>..<rev2>`, when the series does not share an obvious base. Choose whichever matches how you tagged or branched the versions, and keep the base identical on both sides, since a different base makes the pairing meaningless.

## Reading the output

Each line of the report begins with a pair of numbers identifying the commits from the old and new ranges, followed by the commit IDs. A marker between the numbers and the commit summaries records the relationship. An equals sign means the two commits are identical, an exclamation mark means they are similar but differ, a less-than sign marks a commit present only in the old range, and a greater-than sign marks one present only in the new range. Below a changed pair, the report shows a diff of the two patches, so you can see what the rewrite actually altered.

Read the markers before the diffs. A long stretch of equals signs with one exclamation mark tells you the revision touched a single commit, which is a much smaller review than a full series comparison would suggest.

## Worked example

Suppose you have tagged version one and version two of a topic branch, and both were built on the same upstream tip. The following compares them:

```shell
git range-diff origin/main topic-v1 topic-v2
```

The output lists the commits side by side, with the diff of each changed pair printed beneath it. Confirm the tag names first with `git tag --list`, because a typo in a tag produces an error that looks like a mismatch in the series rather than a naming problem.

## Tuning the matching

Pairing is driven by a heuristic. The `--creation-factor=<n>` option adjusts how aggressively the command matches commits that changed substantially, and its default is chosen to suit typical rewrites. Raise the value when a real pair is being reported as an addition and a removal, and lower it when unrelated commits are being paired by accident. Change it only after you have looked at the default output, because the heuristic is usually right and adjustments can hide a real change.

Color can make the report harder to read in logs or when piped into another tool. `--no-color` removes it, and `--dual-color` keeps the colors for the two sides of each comparison, which some people find easier to scan. Pick the option that suits the place where the output will be read.

Keep the base identical on both sides when you compare two versions. If a rebase moved the base between the two tips, the pairing can still look plausible while the differences it reports mix upstream changes with your own edits. Before reading the markers, check that the two tips share the base you expect with `git merge-base`, and fix the arguments if they do not.

For a long series, review the report in order rather than jumping to the changed pairs. Commits that are unchanged in the new version usually carry no information, so a quick scan of the markers tells you which parts of the work were touched and where to spend your attention. Save the output to a file when the series is large, since the diffs beneath each changed pair are easier to read in an editor than in a terminal scrollback.
