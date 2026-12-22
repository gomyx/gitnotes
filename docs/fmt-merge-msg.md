# git fmt-merge-msg: generating the default message for a merge commit

`git fmt-merge-msg` reads the format used in `FETCH_HEAD` from standard input and prints the text Git would normally place in a merge commit, which lets scripts produce identical merge messages without performing a merge.

## Input and output

The command expects lines in the same shape that `git fetch` writes to `.git/FETCH_HEAD`. Each line records an object name, whether it was marked for merging, and a description that names the remote branch or the URL it came from. The command groups those lines, drops entries that were not marked for merge, and writes a one-line summary such as a note that a branch was merged from a named remote. When several branches are present, the summary lists them together.

Because it reads from standard input and writes to standard output, the command has no side effects. It does not touch refs, the index, or the working tree, so it is safe to run as an inspection step.

## Options

`-m <message>` prepends a custom message to the generated text, which is how a team can add a ticket number or a short reason while keeping the automatic summary. `-F <file>` reads the prepended text from a file instead, which suits longer messages. `--into-name <branch>` names the branch that the merge will target, and the generated text mentions that name, which matters when you are merging into a branch other than the one currently checked out.

Scripts often combine these options with a fetch. Running the fetch first populates `FETCH_HEAD`, and then the formatter reads it, so the resulting message matches what a real merge would have produced.

## Worked example

```
$ git fetch origin release/2.4
$ git fmt-merge-msg -m "Bring in the 2.4 hotfixes" --into-name main < .git/FETCH_HEAD
```

The first command records the remote branch in `FETCH_HEAD`. The second prints a message beginning with the custom line, followed by the automatic summary that names `release/2.4` and the target branch `main`. Pipe the output into a file and pass it to `git merge -F` to use it as the merge commit message.

The redirection from `.git/FETCH_HEAD` is the key step. Without it the command has no input and prints nothing useful, which is an easy mistake to make in a script that assumes the file is always current.

## How it relates to a real merge

When `git merge` runs without `-m` or `-F`, it produces its default text through the same formatting logic this command exposes, so a hand-built message should look like what a plain merge would have written for the same input. `--into-name` matters most when several sources are combined in one merge, because the summary then lists each source against the target. If the target is not the branch you have checked out, pass `--into-name` explicitly, since otherwise the generated text can omit or misname that branch.

## Mistakes to avoid

Feeding the command a `FETCH_HEAD` from an earlier fetch is a subtle problem. The file is overwritten by each fetch, so a script that runs fetches in a different order can produce a message for the wrong branch. Read the file immediately after the fetch that the message describes.

Expecting the command to recognise branches that were not marked for merging is also a mistake. Lines that lack the merge marker are skipped by design, so a fetch of a branch that you only wanted to inspect will not appear in the message.

Do not parse the output with the expectation that its wording is fixed. The phrasing can change between Git releases, so scripts should pass the text through unchanged rather than matching on specific words.

Finally, remember that the message is a suggestion. Git's own merge logic uses it only when you have not supplied a message, so review the result before committing, especially when the target branch is not the one you normally work on.
