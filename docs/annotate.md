# The git annotate command

`git annotate` is a compatibility front end that reports, for every line of a file, the commit that last changed it. It predates the more capable `git blame` and survives mainly so that older scripts keep producing the layout they were written against.

## How it differs from blame

Both commands walk history the same way and accept the same revision and line-range arguments. The difference is presentation. Annotate uses the layout that the `-c` flag of blame reproduces, which is the layout older tooling parsed. Blame is the command maintained for new work, and its `--porcelain` output is the stable format for programs. If you are writing something new, call `git blame` instead.

## Options people actually use

- `-L <start>,<end>` limits output to a line range, or to a function when given a regex such as `-L :parse_header:src/parser.c`.
- `-l` prints full object names rather than abbreviated ones.
- `-s` drops author names and timestamps, which leaves a narrow column for scanning a file's shape.
- `-e` shows author email addresses in place of names.
- `-n` adds the original line number from the commit that introduced each line.
- `-w` ignores whitespace-only differences when matching lines to older commits.
- `-M` and `-C` detect lines that were moved or copied within a file or from another file in the same commit. Without them, a block moved between files is credited to the commit that moved it.
- `--ignore-rev <rev>` skips a bulk reformatting commit, so the lines it touched are attributed to whoever last changed their content.

## A worked example

Suppose a formatter commit rewrote indentation across a module, and you want to know who last changed the retry logic inside `fetch_with_backoff`:

```sh
git annotate -L :fetch_with_backoff:src/net/client.c -w --ignore-rev 3f9c2ab
```

The function-name form of `-L` locates the body by regex, `-w` makes whitespace changes irrelevant, and the ignored revision stops the formatter commit from claiming every line. The output shows one line per source line, prefixed by the abbreviated commit name and the author.

## Reading the columns

Each row starts with the abbreviated commit name, then the author or address and a date. Passing `-t` swaps the formatted date for the raw timestamp, which is handy when sorting output by hand. A caret before the commit name marks a boundary, meaning the walk stopped because the parent lies outside the history you asked for. The text on the right is the source line as it stood in that commit, so each row can be checked against the file at that revision.

## Scripting around the output

Because annotate output is meant for people, avoid parsing its columns by fixed offsets. The abbreviated name changes width with the repository, and options such as `-l` widen it further. A script that needs the commit for many lines should use `git blame --porcelain` instead. Each line there begins with a header carrying the full object name, the original line number, and the final line number, and the source text follows a tab.

## Mistakes to avoid

Do not read annotate output as proof of authorship of the logic. The attributed commit is the last one that changed the line, which is often a rename, a merge, or a cleanup. Follow up with `git show <commit>` before drawing conclusions.

Do not forget `-w` when a file was re-indented. Without it, every re-indented line lands on the re-indenting commit even when its code is decades old.

Do not expect the attribution to survive a shallow clone. Annotate stops at the boundary of the history you have. Run `git fetch --unshallow` first if the blame reaches a boundary commit you did not expect.

Do not use annotate in scripts that must keep working across Git releases. Parse `git blame --porcelain` instead, since its layout is documented for machine reading.
