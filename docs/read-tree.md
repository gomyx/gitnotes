# Loading trees into the index with read-tree

`git read-tree` loads one or more tree objects into the index, and with a few flags it can also merge several trees together or place a tree under a subdirectory of the working copy.

## What it reads and writes

The command's main job is to set the index, the staging area that records what the next commit will contain. Given a single tree-ish, such as a commit or a tree ID, it replaces the index entries with those of that tree. It touches the working files only when you ask it to, so by default the index and the files on disk can drift apart. That separation is intentional and is the source of most surprises with the command.

Because it operates on the index directly, `read-tree` is plumbing. Porcelain commands such as `git reset` and `git checkout` are built on it, and reading their source is a good way to see the exact changes they make when you run them.

## Flags

`-m` merges up to three trees into the index, following the same logic a three-way merge uses, and it leaves unmerged entries in place when it cannot decide. `--reset` performs a similar merge but discards unmerged entries rather than keeping them, which makes it a blunter tool. `-u` also updates the files in the working tree to match the new index, and `-i` suppresses that check against the working tree, so it does not require a clean state. `--prefix=<prefix>` places the tree under the named directory in the index, which is the feature most people reach for when importing vendored code. `--index-output=<file>` writes the resulting index to a different file, leaving the live index alone.

## Worked example

Vendoring a library at a known tree means loading that tree under a directory and updating the files on disk in the same step:

```shell
git read-tree --prefix=vendor/zlib/ -u 1f3e2a9
git status --short
```

The `status` output shows the new files as staged additions. Nothing has been committed yet, so you can review the change, adjust it, and commit it with a message that records where the code came from and which version was imported.

## Hazards

Running `git read-tree` with a tree but without `-u` changes the index and leaves the working files exactly as they were. The next `git status` will then report staged reversions, because the index no longer matches the commit you are on. This is correct behaviour, but it surprises people who expected the command to behave like a checkout.

The `-u` flag carries the opposite risk. It rewrites files in the working tree, and it can overwrite local modifications in paths the new tree also contains. Stash or commit your changes first, and check `git status` before and after. Running the command with a prefix into a directory that already holds tracked files is another common source of confusion, so inspect the index with `git ls-files` if the result is not what you intended.

Vendoring workflows benefit from a short checklist. Confirm the tree you name is the one you intend by listing it with `git ls-tree` before loading it, since an ambiguous abbreviated ID produces an error rather than a guess. Record the source commit and the tree ID in the commit message so that a later refresh knows what it replaces. When updating a vendored copy, remove the old files first, or load the new tree into a scratch index and compare it with the current one. Layering a new tree over the old one and hoping leftovers disappear is a reliable way to keep dead files around.

A separate index file is a useful tool for experiments. With `--index-output=<file>` you can build a tree into a throwaway index and inspect it with `git ls-files --stage`, leaving the live index untouched. Setting the GIT_INDEX_FILE environment variable to that file lets commands such as `git diff --cached` read it instead. Delete the scratch file afterwards so that a later session does not pick up a staged state you no longer remember creating.
