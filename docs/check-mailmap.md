# Canonicalizing contacts with git check-mailmap

`git check-mailmap` takes a name and email contact and prints the canonical form that the repository's mailmap rules assign to it. It is the plumbing behind how `git log` and `git shortlog` consolidate one person who has committed under several identities.

## The mailmap file

A `.mailmap` file at the top of the working tree maps old or variant names and addresses to a preferred pair. Each line supplies up to four pieces: a proper name and email for the canonical identity, then the matching name and email to be replaced. Lines beginning with a hash are comments. The file can be applied by any command that honors mailmap, and `check-mailmap` lets you test a single entry before you rely on it.

```sh
git check-mailmap "Jun Okafor <jun@old-domain.example>"
```

If the mailmap contains a rule for that address, the command prints the corrected pair. If not, it prints the input unchanged. Either way, the output is what a log would show.

## Input forms

Contacts can be given as command-line arguments, one per argument, in the form `Name <email>`. The `--stdin` option reads contacts from standard input instead, one per line, which is convenient when checking the authors that `git log --format` produced. Both forms print the canonical result in the same shape.

## Additional mapping sources

`--mailmap-file <file>` adds rules from a file outside the repository, which is useful for testing a proposed mailmap before committing it. `--mailmap-blob <blob>` reads rules from a blob object, so a mailmap stored under a specific revision can be checked without checking that revision out. Rules from these extra sources are applied on top of the repository's own file.

## Practical checks

Run the command on the variant addresses you have seen in the history. Matching them exactly matters, because the lookup compares the email portion literally. A near miss, such as a different capitalization in a domain, falls through unmapped.

Use the result to verify a mailmap before committing it. Once the entries behave as expected, `git shortlog -sne` will show consolidated counts that reflect the true contributor set.

## Reading the mailmap forms

A rule with only a canonical name and email maps a variant address to that identity. A rule that also names an old email maps that exact pair. Adding the old name restricts the match to commits carrying that name, which helps when one address was used by more than one person. Keeping the file sorted by the old address makes it easier for reviewers to scan.

## Interaction with log and shortlog

`git shortlog` applies the mailmap when it summarizes authors, and `git log` does the same when given `--use-mailmap`. The check-mailmap command is the single-contact counterpart, useful for explaining a surprising count. When the output for a contact differs from what you expected, check the entry first, then the spelling of the input, because the match is exact.

## Mistakes to avoid

Do not expect the mailmap to rewrite history. It changes only how names are displayed and summarized. The stored author fields in commits stay as they were.

Do not add a mapping for an address you have not verified. Consolidating two different people under one entry misattributes their work in every summary that follows.

Do not forget the angle brackets when passing a contact. A bare email address is not parsed as a contact in the same way, and the lookup may miss.

Do not depend on a mailmap file that lives only in your working copy when others will run the same reports. Commit it so that every checkout applies the same rules.
