# git commit: recording staged changes as a new commit

Git commit turns whatever is currently in the index into a new commit on the branch that HEAD points to, and it asks for a message unless you supply one on the command line or in a file.

## Where the message comes from

The message can be given with `-m`, which may be repeated to create separate paragraphs, or read from a file with `-F`, where a single hyphen means standard input. Without either option, git opens the editor configured for the repository, and it pre-fills the buffer with a summary of the staged changes as comment lines that are stripped on save. An empty message aborts the commit, which is a useful guard against accidental commits from a script.

## Staging shortcuts

The `-a` option stages every tracked file that has been modified or deleted before committing, but it does not add new untracked files, so a freshly created file still needs `git add`. The `-p` option walks through each change interactively and lets you stage hunks selectively, which is the safest way to split one working session into several focused commits. Using `-a` by habit can sweep unrelated edits into a commit, so many people prefer to stage explicitly.

## Amending the last commit

The `--amend` option replaces the most recent commit on the current branch with a new one that contains the current index and the message you choose. Its hash changes, so the amended commit is not the same object as before. Pairing it with `--no-edit` keeps the existing message untouched, which is handy for a forgotten file. If the old commit has already been pushed, the rewritten branch will need a forced push, and that affects anyone who has based work on it.

## Signing and sign-off

The `-s` option appends a Signed-off-by trailer built from your configured name and email, which some projects require to show that the author accepts their licence terms. The `-S` option, also spelled `--gpg-sign`, signs the commit object with a key configured in git, and it can be set by default through the commit.gpgSign setting. The `--no-verify` option skips the pre-commit and commit-msg hooks, which should be used only when a hook is broken and you understand what it was checking.

```sh
git add src/parser.c
git commit -s -m "parser: reject empty input before tokenizing"
git commit --amend --no-edit
```

## Mistakes that are hard to undo

Committing while HEAD is detached creates commits that no branch names, so they become easy to lose when you check out something else. Create a branch first with `git switch -c`. Committing with nothing staged fails with a message about no changes, and `--allow-empty` overrides that, but an empty commit usually indicates a mistake. Finally, an amend or a reset can discard a message you wanted to keep, so write the message to a file when it is long, because the reflog keeps old commits for a while and makes recovery possible if you act soon.

The --cleanup option selects how the message is trimmed before it is recorded, so check its mode when the message needs exact formatting. The --dry-run option prints the list of paths that a commit would record and exits without creating anything, which is a sensible check before a broad -a commit. For a change that belongs to an earlier commit, the --fixup option with that commit's hash creates a commit whose subject begins with the word fixup, and a later interactive rebase run with the autosquash option moves it beside its target and folds it in. That approach keeps the correction in the right place without manual reordering.
