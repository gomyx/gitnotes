# git rerere: recording and replaying conflict resolutions
git rerere, short for reuse recorded resolution, remembers how you settled a merge or rebase conflict and applies that same settlement when the identical conflict appears again.
The feature is off by default and is quiet once enabled. The sections below cover switching it on, where its records live, the subcommands for inspecting and discarding them, and a worked session with the mistakes that come up when recorded resolutions are reused.

## Turning it on
Set rerere.enabled to true in the configuration. Setting rerere.autoupdate to true additionally stages files that rerere resolved automatically, so you do not have to add them by hand. Leave autoupdate off if you want to review each automatic resolution before it enters the index.

Recording happens during conflicted operations such as merge, rebase and cherry-pick. A resolution is captured when the conflicted file is committed, so an interrupted operation keeps only what was finished.

## Where it stores data
Records are kept under the rr-cache directory inside the git directory. Each conflict gets its own subdirectory keyed by a hash of the conflict text. Each subdirectory holds the preimage, which is the conflicted text as it first appeared, and the postimage, which is your resolution. Nothing is shared with other clones unless you copy that directory yourself.

Unresolved records and resolved records expire on different schedules. Garbage collection removes resolved entries after a long period and unresolved ones after a shorter one, and both periods can be adjusted with the rerere.resolved and rerere.unresolved settings.

## Subcommands
- status lists files with a conflict that rerere recognizes
- diff shows the current conflict against its recorded preimage
- remaining lists conflicted files that have no recorded resolution yet
- forget <pathspec> discards the recorded resolution for a file
- clear removes all in-progress records
- gc prunes old entries

## Worked example
Turn the feature on, merge a topic branch, resolve the conflict by hand, then inspect and discard one record:

```sh
git config rerere.enabled true
git merge topic
# resolve src/parser.c by hand, then:
git add src/parser.c && git commit
git rerere status
git rerere forget src/parser.c
```

The status subcommand is read-only and only lists files whose conflicts it can identify. The forget subcommand removes the stored answer for that file, so the next identical conflict must be resolved manually again.

## Mistakes to avoid
- Expecting a resolution to be recorded for a conflict you abandoned. Only finished resolutions are stored.
- Trusting an automatic resolution without reading it. A conflict that matches the recorded text exactly can still sit in a different context where the old answer is wrong.
- Leaving rerere.autoupdate on in a branch you intend to review line by line, which hides the automatic choices from a casual look at the index.
- Forgetting that records are local. A teammate who wants the same resolutions has to get the rr-cache data by other means.
- Running gc expecting it to keep everything. Old unresolved entries are removed on schedule, and a conflict that returns after that must be settled again.

When a recorded resolution looks wrong, run `git rerere diff` on the file before forgetting it. The diff shows the difference between the stored preimage and the current conflict, which usually reveals whether the surrounding code has changed enough to invalidate the old answer.
