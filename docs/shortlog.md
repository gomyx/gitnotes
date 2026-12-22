# git shortlog

shortlog is a porcelain filter that condenses the output of git log into a per-author digest, which makes it useful for release notes and contributor counts.

## How the grouping works

Without a revision argument, shortlog reads commits from standard input when the input is a pipe, and otherwise walks history from HEAD. Each commit is filed under its author name, and the subject line of every commit is listed beneath that name, indented. Because it consumes the log stream, anything log can select (ranges, date limits, path filters) also limits what shortlog counts.

Author identity comes from the commit headers. If the repository has a .mailmap file at the top level, shortlog uses it to fold several spellings of one person into a single entry, so the same contributor does not appear twice under two addresses.

## Flags worth memorizing

-s (--summary) drops the subject lines and prints only a count per author. -n (--numbered) sorts the authors by that count, largest first, and is almost always paired with -s. -e (--email) appends each author's address in angle brackets, which is the quickest way to spot duplicate identities before you rely on the counts.

-c (--committer) groups by committer instead of author, which matters after a patch series was applied by someone else. -w sets the wrapping width and indentation of the subject lines when you are not using -s. --group=<key> is the general form; it accepts author, committer, or trailer:<field>, so you can group by a Reviewed-by or Signed-off-by trailer.

## Date ranges and revision syntax

shortlog accepts the same revision syntax as log, so a range such as v1.4.0..v1.5.0 limits the digest to commits added between two releases. Date filters such as --since and --until work on the commit date recorded in each commit. A rebased commit keeps its original author date but gets a fresh committer date, so the same change can fall inside or outside a date window depending on which timestamp is consulted. When the question is about a release, a tag-based range avoids the clock entirely.

## Reading the numbers honestly

Do not read the counts as a measure of effort. Merge commits and mechanical renames count like any other commit, so one large reformat can outrank a long run of small fixes. Pass --no-merges through the log selection if merges should not count.

Watch for stale or missing mailmap entries. A contributor who committed under a new address appears as a separate line unless the mailmap maps it, and shortlog cannot guess that two names belong to one person.

Do not forget the revision argument when reading from a terminal. With no range and no pipe, shortlog starts from HEAD, so a script that reads from standard input may silently report the wrong history if stdin is not what you intended.

## One command to try

Count commits per author over the last year on the current branch, highest first:

```sh
git shortlog -sn --since="1 year ago" HEAD
```

The output is two columns: the commit count, a tab, then the author name.

## Histories dominated by merges

A branch that is mostly merges produces a digest weighted toward the people who resolved conflicts or merged upstream, not necessarily the people who wrote the code. Excluding merges before the summary is the usual correction, and it changes the ranking noticeably on long-lived integration branches. An entry with an empty subject line is rare, but it can appear in hand-edited histories, and it is worth scanning the non-summary output once when a count looks odd.
