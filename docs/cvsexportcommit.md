# git cvsexportcommit: replaying one commit onto a CVS checkout

Git cvsexportcommit takes a single commit from a Git history and applies its change to a CVS working copy, which suits teams that still publish through CVS but do their development in Git.

## Prerequisites

The command needs the CVS client installed and an existing CVS working directory that has been updated from the server. It works against a checkout, not against the CVS server directly, so the checkout must already exist and be clean. The commit to export must have a parent that matches the state of that checkout, because the tool compares the change against the files it finds there. If the working copy has local edits, the export can fail or produce a conflict, so start from a clean update.

## Applying a commit

The basic invocation names the commit and the CVS working directory. Without any commit option the tool applies the change to the files in the checkout and leaves the result for you to inspect. This two-step behaviour is useful when you want to review the diff in CVS before anything reaches the server. The verbose option prints each file as it is handled, which helps when a change touches many paths.

```sh
git cvsexportcommit -v -w ~/cvs/project -c 4f1e2d9
```

## Committing to CVS

The `-c` option asks the tool to commit the applied change to CVS after it has been written into the checkout. The commit message is taken from the Git commit, so the wording on both sides stays aligned. Because the commit goes straight to the server, check the result with the CVS status command first when the change is large or unfamiliar. Export one commit at a time, in order, so that each CVS revision corresponds to one Git commit.

## Checks the tool performs

Before it writes anything, the command confirms that the working directory is a CVS checkout and that the commit's ancestry lines up with what the checkout holds. It also refuses some changes that CVS cannot represent faithfully, such as certain rename patterns. If one of these checks fails, the message names the reason, and the safest response is to bring the checkout up to date and try again rather than forcing the export.

## Limits and expectations

The command works on one commit at a time and does not replay a whole branch. Merge commits do not map cleanly onto CVS history, so exporting them requires choosing which parent's changes to apply, and the tool will not make that choice for you. File modes and binary content are handled less reliably than text, so review those paths carefully. Expect the process to be slow on large changes, since every file is written and then committed separately.

## Keeping the two histories honest

Once a commit has been exported, the CVS revision and the Git commit describe the same change, but their hashes and timestamps differ. Record the Git hash in the CVS log message if your team wants to trace one back to the other, and avoid editing the same files directly in both systems at once. If the two histories drift apart, the simplest repair is to reset the checkout from the server and export the missing commits again.

The commit identifier in the example is only an illustration. Any commit on the branch can be used, provided its parent is the state the checkout already holds, since that parent check decides whether the change can be applied at all. Exporting in order, from the oldest commit forward, keeps each CVS revision aligned with its Git counterpart and avoids a series of failed parent checks.
