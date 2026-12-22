# git fsck-objects: the legacy name for the object checker

`git fsck-objects` is an older name for the object-database checker that `git fsck` now provides, kept so that scripts written against the historical command keep working, and it accepts the same family of options.

## Why the older name survives

Git renamed the checker when its job grew beyond raw object checks. The newer name leaves room for reporting on refs, reflogs, and reachability in addition to individual objects. The legacy spelling remained available as a compatibility alias, so that build scripts, cron jobs, and documentation written years ago do not break when a repository is checked after an upgrade.

Because the name is a holdover, it rarely appears in current manuals or tutorials. Encountering it usually means you are reading a script or a runbook that predates the rename, rather than a choice someone made recently.

## Interface and options

The options correspond closely to those of the newer command. Flags such as `--full`, `--strict`, `--unreachable`, and `--connectivity-only` behave as they do in the current spelling, and the output uses the same vocabulary for broken links, dangling objects, and corrupt entries. Consult the current command's documentation for the precise meaning of each flag, because that is where any future changes will be recorded.

Arguments that name objects or trees are passed in the same way, so a script that lists specific object names can keep its arguments unchanged while switching the command name.

## Worked example

```
$ git fsck-objects --strict --full
Checking object directories: 100% (256/256), done.
Checking objects: 100% (19852/19852), done.
```

The output reports progress through the object directories and then through the objects themselves, with no error lines, which means the store passed the strict and full checks. The same invocation written with the current name produces the same findings, so the two can be used interchangeably in a migration plan.

If a script needs to run on very old installations as well as new ones, keeping the legacy name is the portable choice. Where only current versions matter, replacing it with the newer name is a one-line change.

## Migrating scripts

A practical migration is a search and replace across build files, cron entries, and pipeline definitions, changing the legacy name to the current one. The options are shared, so most invocations need no other edits. Check the exit status of each replaced line afterwards, and update any parser that depended on a specific output line. Committing each migrated file separately makes an unexpected difference easy to revert.

## Mistakes to avoid

Writing new automation with the legacy name adds a dependency on an alias that may be retired later. Choose the current name for anything you create today.

Assuming the two commands differ in what they check is a mistake. The legacy spelling is a route to the same checker, so a clean result from one is a clean result from the other.

Running either command in a repository with a damaged index does not fix the index. The checker reads object storage, and index problems need separate handling such as rebuilding the index from the working tree.

Finally, a check that prints nothing is not the same as a check that never ran. Confirm the exit status when the command is part of an automated gate, because a misspelled option or a missing repository can fail without producing the lines you expected.
