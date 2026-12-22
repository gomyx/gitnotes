# Fingerprinting diffs with patch-id

`git patch-id` reads a patch on standard input and prints a checksum of its changed lines, ignoring line numbers and most whitespace, so that two commits making the same logical edit produce the same identifier.

## What the identifier covers

The checksum is built from the content of the hunks, not from the position where those hunks land. That is why a change applied to a file that has since gained lines above it still matches its original form. Line numbers in the `@@` headers are discarded, and so are the object IDs on the `index` lines. What remains is the set of added and removed lines, grouped by file, which is the part of a diff that describes the edit itself.

Whitespace handling is partial rather than total. Trailing spaces and some differences in indentation can be normalised away, but a substantive rewrap or a reformatting pass usually changes the identifier. Treat a match as strong evidence of equivalence and a mismatch as a sign that the edits differ in content, rather than as proof in either direction.

## Reading its output

For each patch the command prints two fields separated by a space: the patch identifier, followed by the object ID of the commit the patch came from. When the input contains a single patch, you get one line. Feeding several patches in turn gives you one line per commit, and you can sort or join those lines to find pairs that share an identifier.

Because the first field is a digest rather than a name, it is meaningful only for comparison. You cannot recover the diff from it, and you should not store it as if it identified a particular revision, since the same logical change can be made in many commits over a project's life.

## Worked example

To compare two commits that you suspect are the same change made on different branches, pipe each one through the tool and check whether the first fields agree:

```shell
git show a1b2c3d | git patch-id
git show e4f5a6b | git patch-id
```

If both lines begin with the same digest, the two commits carry the same edit to the same lines in the same files. A different digest does not rule out a close relationship, since a small follow-up tweak will change the identifier even when most of the work was shared.

## Where git uses it

Two everyday features compare these identifiers internally. `git cherry` lists commits on one branch that have no counterpart, by identifier, on another branch, which lets you see at a glance which work has already been applied upstream. The commit selection step of `git rebase` makes a similar comparison, so that a commit whose change already exists on the target branch can be dropped instead of being applied a second time and producing a conflict or a redundant change.

Knowing this helps when a rebase unexpectedly skips a commit. Check whether an equivalent change is present on the target branch, because the identifier matched even though the commit hash did not. If you need to inspect the decision, `git range-diff` shows the same two series side by side with more context.

Identifiers are most useful when you compare large batches of commits at once. Run the command over every commit in two ranges, sort the output by the first field, and the lines that appear in both lists point to edits that exist on both sides regardless of their hashes. Lines that appear in only one list show work that has no counterpart yet, which is a quicker overview than reading two long logs side by side.

Keep in mind what an identifier cannot tell you. It does not indicate whether a change is correct, complete, or well tested, and two commits with matching identifiers may have been written by different people for different reasons. Use the match as a pointer to examine further, and read the commits themselves before deciding that one of them can be dropped or ignored.
