# Validating reference names with git check-ref-format

`git check-ref-format` decides whether a string is a legal reference name under Git's naming rules. It exits 0 for a valid name and nonzero otherwise, so scripts can use it to reject bad branch or tag names before attempting to create them.

## What the rules forbid

A reference name must not contain a space, a tilde, a caret, a colon, a question mark, an asterisk, an opening bracket, a backslash, or a sequence of two dots. It cannot end with a slash or with a dot, and it cannot end with the suffix `.lock`. A component may not begin with a dot. Control characters are also rejected. These constraints keep reference names usable as file paths on every platform Git supports, and they protect the revision syntax, which uses several of those characters as operators.

Each name must contain at least one slash, which keeps refs in a namespace such as `refs/heads/`. The `--allow-onelevel` option lifts that requirement, which is needed for names like `HEAD`. Use it only when the name genuinely lives at the top level.

```sh
git check-ref-format refs/heads/feature/parser-cleanup && echo ok
git check-ref-format --allow-onelevel HEAD && echo ok
```

Both lines print `ok` when the names are valid. A name with a trailing dot or a double dot would fail the first check, which is the usual reason a script rejects user input.

## Normalizing input

`--normalize` collapses runs of slashes and removes a leading slash before validating, so a name such as `//refs///heads/main` is reduced before the check runs. The normalized result is printed when the name is valid. This is useful when accepting names typed by people who vary their slashes.

## The branch shorthand

`--branch` takes a branch name in its short form and expands it to a full branch name. It understands the `@{-1}` notation, which refers to the branch you were on before the current one, so `git check-ref-format --branch @{-1}` prints that branch's name. Scripts that switch branches often use it to recover the previous name reliably.

## Using it in a script

A typical wrapper reads the candidate name, runs the check quietly, and rejects input on a nonzero status before any branch or tag command sees it. Pair it with an existence test such as `git rev-parse --verify --quiet` on the full reference name, so a malformed name and a name that is already taken produce distinct messages.

## Common rejected names

Names ending in `.lock`, names containing `..` or `@{`, and names containing a space are the usual rejections. A bare `@` is also refused. The command reports only whether a name passes, not which rule it broke, so when a user needs an explanation, state the relevant rule from the list above in your own error message.

## Mistakes to avoid

Do not validate a name and then assume it is unique. Validity says only that the name is well-formed. An existing ref with that name still blocks creation, so check for it separately.

Do not reject a name merely because it contains a slash-separated path. Slashes are how Git groups references, and nested names are normal.

Do not expect the check to test case sensitivity. Two names that differ only in case are both valid on common file systems and may collide on others, and that is a separate concern.

Do not use the command to clean up an existing ref. It reports on the string you pass in, and renaming a live ref requires `git branch -m` or an update-ref call.
