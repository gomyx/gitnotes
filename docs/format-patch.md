# git format-patch: turning commits into mailable patch files

`git format-patch` writes each selected commit to its own file in the mbox-style patch format, so the changes can be sent by email, attached to an issue, or applied elsewhere with `git am`.

## Choosing the commits

The command takes a revision range. `origin/main..HEAD` selects every commit on the current branch that is not on `origin/main`, which is the usual request when preparing a series for review. A single count such as `-3` selects the last three commits on the current branch. Ranges are applied in order, and the files are numbered in that same order, so a reviewer can read them top to bottom.

The `--root` option includes the initial commit of a history in the output, which is needed when the first commit itself is part of the series. Without it, the command starts from the commit after the root.

Patches normally include the commit's author, date, subject, and message, followed by the diff. The author line is taken from the commit itself, so the patch identifies the person who wrote the change rather than the person who generated the file.

## Output and numbering

`-o <dir>` sends the files to a directory, which keeps a working tree tidy. `--stdout` prints the whole series to standard output as one stream, which is convenient for piping into other tools or for pasting into a message. `-N` or `--numbered` puts a sequence number in each subject line, and `--no-numbered` removes it. `--start-number=<n>` changes where the count begins.

`--subject-prefix=<prefix>` replaces the default bracketed `PATCH` label, which is how projects request a tag such as a version name or a component. `-v<n>` marks the series as revision `n`, so reviewers can distinguish a reroll from the original. `--cover-letter` adds an extra file at the front of the series for an overview; the file is written with placeholders that you should edit before sending.

`-s` or `--signoff` appends a sign-off line to each message, which some projects require. The option adds a line; it does not verify anything about the author.

## Worked example

```
$ git format-patch -v2 --cover-letter -o outgoing/ origin/main..HEAD
outgoing/v2-0000-cover-letter.patch
outgoing/v2-0001-parser-handle-empty-input.patch
outgoing/v2-0002-tests-cover-empty-input.patch
```

The command writes a cover letter and two patch files, all marked as the second version of the series. The filenames begin with `v2-` because of the `-v2` option. Edit the cover letter, then send the files in order. A maintainer can apply the whole series with `git am outgoing/*.patch` after checking it out on a fresh branch.

## Mistakes to avoid

Generating a series from the wrong base is the most common problem. Always double-check the range, because a typo such as `origin/main` against a stale local `main` can include unrelated commits.

Forgetting to edit the cover letter leaves placeholder text in the email, which reviewers notice. Treat the file as a draft.

Renumbering after sending is confusing. If you reroll a series, use `-v` with a higher number instead of reusing the old numbering, so the thread stays readable.

Finally, the files record the commit's identity and timestamps, which are part of the patch. If you need an edited commit to appear differently, amend or rebase the commit first and then generate the patches again, rather than editing the files by hand.
