# Searching history with the pickaxe options

The pickaxe is the informal name for `git log -S` and `git log -G`, the two options that filter history down to commits whose diffs add or remove a given string or pattern.

## Two flavours: -S and -G

`-S<string>` selects commits in which the number of occurrences of the string changed between parent and child. It is a count comparison, not a search through diff text, so a commit that moves a line from one place to another without changing how many copies exist will not be reported. That behaviour is what makes `-S` good for finding the commit that introduced or removed a particular identifier, a constant, or a function call.

`-G<regex>` is broader. It selects commits whose diff contains at least one added or removed line matching the regular expression. Because it looks at the changed lines themselves, it catches moves and reformatting that `-S` would miss, at the cost of more noise. Choose `-G` when the thing you care about is a pattern rather than a fixed count of occurrences.

By default `-S` treats its argument as a literal string. Adding `--pickaxe-regex` tells it to interpret the argument as a regular expression, which makes the two options converge on similar results with different counting rules.

## Narrowing the search

Pickaxe searches get slow on large histories, so narrow them where you can. A pathspec after `--` limits the walk to the files you suspect, and `--oneline` keeps the output compact enough to scan. `--pickaxe-all` changes the output so that every file touched by a matching commit is shown, not only the files that contained the match, which helps when the change spans several modules and you want to see the full commit.

Combining pickaxe with a date range or an author filter works as it does for any other `git log` query, and the filters apply before the diff comparison runs, which keeps the cost manageable on busy branches.

## Worked example

Suppose a timeout constant disappeared from the codebase and you want the commit that removed it, limited to one directory:

```shell
git log -S'REQUEST_TIMEOUT_MS' --oneline -- src/net/
git log -G'timeout\s*=\s*[0-9]+' --oneline -p -- src/net/client.c
```

The first command answers the question directly if the constant appeared or disappeared as a count change. The second catches the case where a retry or timeout value was reassigned, since the regular expression matches the assignment line regardless of how many occurrences existed before and after.

## Reading the results

A commit listed by `-S` changed how many copies of the string exist, so the diff for that commit is the first place to look. If the count went up, the commit introduced the string. If it went down, the commit removed it. Note that a commit can appear in the results for a string that was merely renamed nearby, because the rename changed a count somewhere in the same change.

Results from `-G` need more judgement. A commit may match because of a comment that mentions the pattern or because of an unrelated edit on a line that happens to match. Read the patch, not only the summary line, before deciding that a commit is the one you need. When a result is surprising, rerun the query with `-p` and a narrower pathspec so that the matching lines are visible in context.

Pickaxe queries also combine well with `git blame` when a matching line is found but its origin is unclear. Use the pickaxe to identify the commit that changed the count, then blame the file at that commit's parent to see who wrote the surrounding code at the time. That often explains a change better than the commit message does.
