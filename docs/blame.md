# Attributing lines with git blame

`git blame` shows, for each line of a file at a given revision, the commit that most recently introduced that line's current text. It answers "who changed this, and when" without requiring you to read the full history of the file.

## Reading the default output

Each output line starts with an abbreviated commit name, followed by the file name when it differs, the author, the date, the line number, and the content. A leading caret on the commit name marks a boundary commit, which means the history walk stopped there because the parent is outside the range you asked for. Boundaries are normal in shallow or partial clones and are harmless otherwise.

## Options for real investigations

- `-L <start>,<end>` restricts output to a range. A regex form, `-L /pattern/,+10`, starts at the first matching line.
- `-w` ignores whitespace when deciding which commit owns a line. It is the first flag to reach for after a reindent.
- `-M` detects lines moved within a file, and `-C` detects lines copied from other files changed in the same commit. Pass `-C` twice to search the entire history for copies, which is slow but thorough.
- `--ignore-rev <rev>` treats a named commit as transparent. Keep a list of such commits in a file and point `blame.ignoreRevsFile` at it, and every blame in the repository honors the list.
- `-e` substitutes email addresses for names, and `-s` suppresses author and time, which is handy for a compact view.
- `--porcelain` and `--line-porcelain` emit machine-readable records. Use them in scripts rather than parsing the default layout.

## An example that skips a formatting commit

The following command blames a parser module while ignoring a repository-wide formatting change and whitespace differences:

```sh
git blame -w --ignore-rev 8d1e0f4 -L 210,240 -- src/parser/tokens.rs
```

Lines whose only change was the formatter's rewrite are credited to the commit that last altered their logic, so the report answers the question you actually have.

## Limiting work on large files

Blame can be slow on files with long histories. The `-M` and `-C` detection passes cost the most, so enable them only when the question requires it. Restricting the range with `-L` cuts the work considerably, because only lines inside the range need attribution. For repeated questions about one file, parse the porcelain output once and cache it rather than rerunning the command for each query.

## Working with merged histories

When a file arrived through a merge from another line of development, blame follows the merged branch. Lines that came in that way are credited to commits on the merged side. That is correct, but it can surprise someone who expects the merge commit to own them. Pass `--first-parent` to follow only the mainline when the merge should act as the unit of change.

## Pitfalls

Blame attributes the last change to a line, not the reason for it. A one-character fix to a long-standing bug shows the fixer's name, while the logic may be decades old. Read the commit before judging.

Renames reset attribution unless the rename commit is itself the last change. Blame follows renames it can detect, and `-M` and `-C` improve detection, but a rewrite that changes most of a file's text defeats it.

Do not forget that blame reflects the revision you give it. Running it against a dirty file shows the committed version, so uncommitted edits appear under the placeholder for work in progress.

When a line appears attributed to a merge commit, look at the second parent. The change usually came in on the merged branch, and the merge commit only recorded where it landed.
