# git log

git log lists commits reachable from one or more starting points, newest first, and it can filter and format them in many different ways.

## Choosing where history starts

With no arguments, the walk begins at HEAD. A branch, tag, or commit name narrows or redirects the starting point, and a range such as main..feature lists only commits on one side that are absent from the other. The --all flag starts the walk from every reference in the repository, which shows the whole picture when several branches have diverged. The --first-parent flag follows only the first parent of each merge, which turns a busy history into a readable sequence of integrations.

## Shaping each entry

The --oneline form prints one short line per commit, and --graph draws the branch structure beside it. The --format and --pretty options accept templates, so you can select exactly the fields a script needs. The --decorate option labels commits with the references that point at them. For changes, -p prints the full patch, --stat prints a summary of files and line counts, and -n limits how many commits appear. Combining these produces compact views that suit a terminal.

## Filtering the commits

The --author and --grep options select commits by author or by message text. Adding --regexp-ignore-case makes the message search case-insensitive. The --since and --until options take dates in several formats, so ranges such as the last two weeks are easy to express. For content searches, -S finds commits that changed the number of occurrences of a string, which is useful when tracking when a function was introduced or removed. The -L option traces the evolution of a line range within one file.

## Example

A compact overview of all branches, with labels and a graph, looks like this:

```
git log --oneline --graph --decorate --all
```

Each line shows an abbreviated commit name, its labels, and its subject. The graph column shows where branches split and rejoin, which makes it easier to see which branch a merge came from.

## Traps

Paths are a common source of trouble. When a file name also happens to be a branch or tag name, git log may treat it as a revision. Placing a double dash before the path removes the ambiguity, as in git log -- src/parser.c. Without it, the command can report that the path does not match any revision, or it can silently show the wrong history.

Author and message filters are easy to misread. The --author pattern is matched against the author line as a regular expression, so a dot or parenthesis in a name changes the meaning. Use a plain substring when you want literal matching, and quote the pattern so that the shell does not expand it first.

Finally, the --since and --until filters compare against committer timestamps, which a rebase rewrites. A branch you rebased yesterday may therefore look recent even when its original work is old, and a list can seem to skip material you expected. Check the timestamps with a custom --format if a filtered result looks wrong.

## Limiting and paging

The -n option caps the number of commits shown, which is handy for a quick look at recent work. The global --no-pager option, placed before the subcommand as git --no-pager log, turns off the pager for a single invocation, while configuration can change the default for every run. Combining a small count with a compact format gives a fast summary of the latest changes.

## Reading the output in scripts

Interactive output is paged, which is pleasant to read but unhelpful inside a script. Redirect the output or disable the pager for a single invocation when you need to process the list programmatically. A custom format with explicit field placeholders is more stable than parsing the default layout, because the default can change between versions.
