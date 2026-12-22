# Deleting unreachable objects with prune

`git prune` deletes loose objects that no reference can reach and that are older than an expiry age, and it is normally run by `git gc` rather than typed by hand.

## Expiry window

Age is the safety margin. By default an unreachable loose object is kept until it is about two weeks old, which gives concurrent operations time to finish writing and linking objects they have just created. Objects that are still reachable from a branch, tag, or reflog entry are never removed. The reflog counts as a reference, so a commit you reset away from stays available until the reflog entry that names it has itself expired.

Only loose objects are candidates. Objects stored inside a packfile are not touched by `prune`, and they leave the repository only when a repack writes a new pack that omits them.

## Flags

`-n` and `--dry-run` report what would be removed without deleting anything, and `-v` or `--verbose` names each object as it is handled. `--expire=<time>` replaces the default age with a value of your choosing, and `--progress` shows a counter during long runs. The age you pass controls how aggressively recent unreachable objects are discarded, so a value of `now` is correct only in tightly controlled situations.

## Worked example

Before deleting anything, look at what the command would consider garbage and how much space the loose objects occupy:

```shell
git prune --dry-run --verbose
git count-objects -v
```

The dry run prints the names of objects that would be removed. The `count-objects` output shows the loose object count and disk usage, so you can compare the figures after a real run and confirm that the cleanup had an effect worth the trouble.

## Before you delete anything

Most people never need to invoke `prune` directly, because `git gc` schedules it with the correct expiry. If you do run it, leave the expiry at its default unless you have a specific reason to change it, since a short window can remove an object that a concurrent fetch or commit is about to make reachable. Running `git fsck --unreachable` first lists the same candidates from a different angle and can reveal work you forgot about, such as a dangling commit from an abandoned rebase.

Remember that prune does not decide what is important to you, only what is reachable. An unreachable commit that you still want should be given a branch or tag before the expiry passes, because after that point recovery depends on the object surviving in a pack that happens to be untouched.

Consider how prune fits into the lifecycle of a clone. A fresh clone contains almost no unreachable objects, because a transfer brings over only what the remote's refs reach. Unreachable loose objects appear mostly through local activity: amended commits, abandoned rebases, discarded stashes, and experiments that were never named. Each of those leaves a commit with no name, and the reflog keeps it visible for a while. Once the expiry window has passed, the object is eligible for removal, and the next prune or gc takes it. That sequence explains why an abandoned commit can linger for weeks and then vanish without any visible event.

Scripts that call prune should avoid running it while another process is mid-operation in the same repository. The default window protects ordinary cases, but a very short custom expiry can remove an object that a running fetch has written and not yet linked. On a busy shared repository, schedule cleanup for a quiet period, keep the default window, and let git gc make the decision. Running the dry form first in the same script leaves a log of what was considered, which is valuable when someone later asks why a particular object disappeared.
