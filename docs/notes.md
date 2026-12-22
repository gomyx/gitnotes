# Attaching notes to commits with git notes

`git notes` attaches free-form text to an existing object without changing that object's ID, which makes it a place for annotations that should not be rewritten into the commit message.

## Where notes live

Each note is a blob stored inside a tree, and that tree is reached through a ref. The default ref is `refs/notes/commits`. Because notes sit beside the commit graph rather than inside it, adding one never alters the hash of the commit it describes, so history keeps its shape. Notes attached to other kinds of objects, such as tags or trees, can live in separate namespaces that you select with `--ref`.

Notes stay local by default. A plain `git push` does not send the notes ref, and a fresh clone does not fetch it, so a note is visible only on the machine where somebody created it until the ref is moved deliberately. Teams that depend on notes usually add an explicit fetch refspec so that every clone receives them.

## Options people actually use

The subcommands you will reach for most often are `add`, `show`, `append`, `remove`, and `list`. `add` refuses to overwrite an existing note unless you pass `-f`, so a second run against the same commit fails with a message pointing you there. `append` adds text beneath what is already present, which suits a running log of review decisions. The `-m` flag takes an inline message, while `-F` reads the message from a file, and `-` in that position means standard input.

`--ref=<name>` lets you keep several independent note sets, for example one for review outcomes and another for build results. Each set lives under its own ref, so the sets can be pushed and fetched separately, and deleting one does not disturb the others.

## Worked example

Suppose a commit introduced a regression that only appears on one architecture. You can record that finding without touching the commit at all:

```shell
git notes --ref=review add -m "Fails on arm64 runner; see ticket 412" 3fa9c1e
git notes --ref=review show 3fa9c1e
git log --notes=review --oneline -3
```

The `git log --notes=review` invocation prints the note beneath each matching commit. Ordinary `git log` output stays unchanged because the default notes ref is not consulted, which is what you want when the annotation is meant only for a review audience.

## Mistakes to avoid

Do not assume notes travel with clones. A teammate who runs `git clone` will not see them, and fetching ordinary branches will not bring them down either. Avoid treating notes as a replacement for a commit message that explains the change itself. A note is easy to lose if nobody fetches its ref, whereas the message belongs with the history it describes.

Rebasing is the other trap. When `git rebase` rewrites commits, notes attached to the old commits are not carried onto the new ones unless the `notes.rewrite` configuration names the command in question and the rewritten commits are linked to their originals. Check that setting before you depend on notes across a rebase, and verify the result with `git notes list` afterwards so that a missing annotation is noticed early rather than discovered during an audit months later.

A workable convention is to keep each note to a one-line verdict followed by a pointer to where the evidence lives, such as a ticket or a test log. Notes are free text, so nothing prevents two people from attaching contradictory statements to the same commit. Agree on who may add or replace a note before the first one goes in. To audit an annotation set, `git notes --ref=review list` prints the note IDs and the objects they describe, and comparing that output with a plain `git log` shows which commits remain unannotated.
