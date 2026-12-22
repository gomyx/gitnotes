# Applying single commits with git cherry-pick

`git cherry-pick` replays the change introduced by one or more existing commits onto the current branch, producing new commits with the same diffs but new identifiers. It is the standard way to carry a specific fix across branches without merging everything that came before it.

## Basic use and ranges

Naming a commit replays its change on top of HEAD. Naming a range with two dots replays every commit in it, in order, which is useful for moving a short series. The range is exclusive at the start, so `A..B` picks up the commits after A up to and including B.

```sh
git cherry-pick 4b7e912
git cherry-pick -x release-3.0..main
```

The first line applies one commit. The second applies the commits on `main` that `release-3.0` lacks, and `-x` records the original commit in each new message so the provenance survives.

## Recording provenance

`-x` appends a line naming the source commit to the message, which later readers can follow. `-s` adds a sign-off trailer for the person running the pick, which some projects require. `-e` opens the message for editing before the commit is written. These three options change only the message, so they are safe to combine.

## Merge commits

A merge commit has more than one parent, and Git cannot know which side should serve as the baseline for the replayed change. `-m` with a parent number answers that question. Parent 1 is the branch the merge was made into, and selecting it replays the changes that the merged branch brought in relative to that base. Picking a merge without `-m` fails, and that failure is a feature, since guessing would silently produce the wrong diff.

## Interrupted picks

If a pick conflicts, Git stops and leaves the conflict markers in the working tree. Resolve the files, stage them, then run `git cherry-pick --continue`. To abandon the sequence, use `--abort`, which restores the branch to where it stood before you started. `--skip` drops the current commit and moves to the next, which is appropriate when the change is already present. `--quit` stops the sequence and keeps any commits already made, which differs from `--abort` in exactly that respect.

## Picking onto a different branch

To carry a fix onto a release branch, check that branch out first, then pick. Use `-x` so the release history names its source, and run that branch's tests before pushing. When one fix is needed on several branches, record the commit hash once and repeat the pick, rather than retyping a message that might drift between them.

## Cherry-picking a range safely

A range pick stops at the first conflict and leaves the rest of the sequence pending. Finish or abort that sequence before starting another operation, because Git refuses to begin a new sequence while one is in progress. The status output names the commit that failed, and `git cherry-pick --continue` resumes at the next one.

## Mistakes to avoid

Do not pick a commit that is already on the branch under a different identifier without checking first. `git cherry` shows such duplicates, and picking them again creates redundant history that is tedious to untangle later.

Do not forget that the pick replays a diff against the current HEAD. Context that the commit assumed may be absent, which turns a clean-looking change into a conflict or a subtly wrong result. Build and test after each pick.

Do not use `-n` as a shortcut without remembering it. It stages the change and leaves the commit to you, so a forgotten commit step can be mistaken for a finished pick.

Do not mix `--abort` and `--quit` when you want to keep partial results. Choose the one whose behavior matches what you intend to keep.
