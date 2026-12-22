# git update-ref

update-ref sets, deletes, or verifies a reference to a given object id. It can also check that the reference still holds the value you expected, so concurrent updates do not silently overwrite each other.

## The basic form

The simplest use passes a reference name and a new object id, which points the reference at that object. A third argument, the old value, turns the call into a compare-and-swap: the update happens only if the reference currently holds that old id, and otherwise the command fails and changes nothing. Supplying the all-zero id as the old value means the reference must not exist yet, which is the standard way to create a ref without racing another writer.

-d deletes the reference, and given an old value it deletes only when the value matches. -m writes its text into the reflog, which helps explain automated changes later. --no-deref updates a symbolic reference itself rather than the ref it points to, which matters when you want to replace a symref with a plain value.

## Batch mode

--stdin reads many updates from standard input, one per line, so a set of ref changes can be applied together. Each line begins with a verb: create, update, delete, or verify. A create line requires the ref not to exist, an update line may carry an old value, and a verify line checks a value without changing it. With --batch-updates the set runs as one transaction, so either every line takes effect or none do. -z switches the separator to NUL, which is safer when ref names might contain unusual characters.

## Transactions in batch mode

Moving several refs that must agree with one another calls for the batch form. If any line fails validation, such as a create on a name that already exists, the whole batch is rejected. A crash partway through a sequence of single calls, by contrast, can leave the repository split between old and new values.

## Compare-and-swap

Advance a cache branch to the current commit, but only if nobody has moved it since it was read:

```sh
old=$(git rev-parse refs/heads/cache)
new=$(git rev-parse HEAD)
git update-ref -m "cache: rebuild from HEAD" refs/heads/cache "$new" "$old"
```

If the branch changed between the two reads, the update fails and the branch keeps the value the other writer set. Report that failure rather than retrying blindly.

## Points to check

update-ref moves references and nothing else. Neither the index nor the checkout changes, so a branch moved this way can leave the checkout showing changes relative to the new target. Follow it with switch or reset when the checkout should track the move.

Passing a wrong old value is a common source of confusion because the error message is terse. Read the reference with rev-parse right before the call, in the same script, rather than reusing a value from earlier in a long run.

Deleting a reference does not delete the commits it pointed to. Those objects remain until they become unreachable and garbage collection runs, so a deleted branch can usually be restored by writing its old id back.

## Reflog messages

The -m text becomes the reflog entry for the ref, and git log -g or git reflog displays it. A specific message, such as the name of the script and the reason for the move, makes later investigation far easier than the default. The message does not affect the update itself, only the recorded history of it.

## Symbolic refs and --no-deref

Without --no-deref, updating a symbolic ref moves the ref it points to, which is usually what you want for branch names. With --no-deref the symbolic ref itself is replaced by a direct value. Choose the form deliberately, because replacing HEAD this way detaches it from its branch with no warning in the output.
