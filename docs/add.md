# git add

`git add` copies the current content of working-tree files into the index, so that the next commit will record exactly that content.

Staging is a snapshot, not a link. Editing a file after `git add` leaves the index holding the older version, and `git status` will show the file in two states at once.

## What it changes

Nothing in the repository history changes when you run `git add`. The index, which lives in `.git/index`, gets a new entry for each path you name, and the blob object for the content is written to the object store. A later `git commit` reads the index, not the working tree, so only the staged content becomes part of the commit.

Pathspecs decide which files are touched. `git add notes.txt` stages that one file, `git add src/` stages everything under that directory, and `git add .` stages from the current directory down. Since Git 2.0, `git add <pathspec>` also stages deletions that match the pathspec, which older versions left for `git add -u`.

## Options people actually use

- `-p` or `--patch` walks through each hunk and asks whether to stage it. It is the tool for splitting one edited file into two commits.
- `-u` or `--update` stages changes to files Git already tracks, including removals, and ignores untracked files.
- `-A` or `--all` stages everything in the working tree, including new files and removals, regardless of the current directory.
- `-N` or `--intent-to-add` records a path in the index without content, so `git diff` shows it as a new file.
- `-n` or `--dry-run` lists what would be added and changes nothing.
- `-f` or `--force` adds a path that an ignore rule would otherwise skip.

## Worked example

The sequence below edits two files, stages only one of them, and checks the result. The second file stays unstaged so it can go into a separate commit.

```sh
git status --short
#  M parser.c
#  M README.md
git add parser.c
git status --short
# M  parser.c
#  M README.md
git commit -m "parser: handle empty input"
```

The `M` in the first column marks the staged change, and the space marks the unstaged one. After the commit, `README.md` still shows as modified and is ready for its own commit.

## Mistakes to avoid

`git add .` looks like "everything", but it is limited to the current directory, so run it from the repository root when you want the whole tree. The opposite error is staging a build directory or a generated file because it was not listed in `.gitignore`; `git status` before every add catches it.

Forgetting that the index is a snapshot is the most common confusion. If you edit a file after staging it and then commit, the commit contains the older content. Stage again, or use `git add -p` to see exactly what the commit will hold.

Adding a large binary by accident is harder to undo than it looks, because the blob stays in the object store until the history is rewritten. Unstage it with `git restore --staged <path>` right away.

## Adding in batches with patch mode

Patch mode is interactive by default, which is awkward in a script. In a terminal, the prompt offers choices such as `y` to stage a hunk, `n` to skip it, `s` to split it into smaller hunks, and `e` to edit it by hand. Use it when one file holds two unrelated changes, and stage the hunks that belong to the first commit. The staged result is visible at once with `git diff --cached`, which shows what the next commit will contain.

## Checking the staged result

Before committing, read the staged diff rather than the working tree. `git diff --cached` shows only what the index holds, so any hunk you forgot to stage is left out of the review. A quick `git diff --cached --stat` gives the file list and line counts when the change is large.
