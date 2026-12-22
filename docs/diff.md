# git diff: comparing the working tree, the index, and commits

`git diff` is the porcelain command that prints line-level changes between two of Git's storage areas or between two commits, and it is usually the first tool people reach for when they want to see what has changed.

## Choosing what gets compared

With no arguments, `git diff` compares the working tree against the index, so it shows edits that have not been staged yet. Adding `--staged` (or its synonym `--cached`) flips the comparison to the index against `HEAD`, which previews exactly what the next commit will contain. `git diff HEAD` skips the distinction and compares the working tree against `HEAD`, so staged and unstaged edits both appear.

Passing two revisions compares their trees directly. `git diff main feature` shows every file that differs between the tip of each branch. The two-dot form `main..feature` is accepted as a synonym for that pair of tips, while the three-dot form `main...feature` compares `feature` against the merge base of the two branches. That difference matters when `main` has moved on since `feature` was cut: the three-dot form shows only what `feature` introduced.

## Shaping the output

Several options trade detail for brevity. `--stat` prints a histogram of changed lines per file, `--numstat` prints the same counts in a machine-friendly form, and `--name-only` and `--name-status` print only the paths, the latter with a status letter such as `M`, `A`, or `D`. `-U<n>` changes how many lines of context surround each hunk, and `-U0` strips context entirely, which is handy when parsing hunk headers in a script.

For prose and minified files, `--word-diff` marks changed words inline rather than showing whole lines as removed and added. `--check` flags whitespace errors such as trailing spaces and tabs mixed with spaces. `--exit-code` makes the command return 1 when differences exist, and `--quiet` implies that behaviour while suppressing output, which is useful inside shell conditionals. `--diff-filter` limits the output to chosen change types, for example `--diff-filter=D` lists only deletions.

## A short worked session

```
$ git diff --stat
$ git diff --cached -- src/parser.c
$ git diff main...feature --name-status
```

The first line summarises unstaged churn across the repository. The second narrows the staged view to one file, which is a good last check before committing a change to a parser. The third lists the files a feature branch touched since it diverged from `main`, using the merge-base form so unrelated later work on `main` stays out of the listing.

## Mistakes that catch people

Untracked files never appear in `git diff`, because Git has no recorded content for them to compare against. If you want a new file to show up as an addition, run `git add -N <path>` to register it with intent-to-add. Remember also that ignored files are invisible to the command for the same reason.

An empty result right after `git add` is expected, not a sign of a problem. The staged changes are now in the index, so plain `git diff` has nothing left to report; switch to `--staged` to see them.

Confusing `..` with `...` is the most common source of surprising output. Read the form you typed carefully before trusting a list of files, especially in review. When the output is long and you are piping it, add `--no-pager` or set `GIT_PAGER` so a pager does not swallow the lines you need.

Finally, do not treat `git diff` output as a patch you can feed to `git apply` without checking it first. Options such as `--word-diff` and `--color-words` produce output that is meant for reading, not for applying.
