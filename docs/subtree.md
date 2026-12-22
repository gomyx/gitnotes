# git subtree

subtree is a contributed extension that vendors another project into a subdirectory of your repository, and can later push changes made there back to the original project.

## Where it comes from

subtree is not part of the core command set. It lives in the contrib area of the git source and is installed as a separate program that git runs when you type git subtree. On this machine it is present in git's execution directory, but a minimal installation may lack it. Its behavior is documented in its own usage text rather than the main manual, and its option set is smaller than the core tools.

Unlike submodules, subtree stores no pointer. The foreign history is merged into your history under a prefix, so the vendored files are ordinary tracked files in every clone and nothing extra is needed to build.

## The four operations

add brings a foreign project into a new prefix, and --squash collapses the imported history into one commit, which keeps your log readable. merge integrates later changes from the foreign project into an existing prefix. pull fetches and merges in one step. push extracts the commits that touched the prefix, rewrites them as if they had been made at the root of the foreign project, and sends them upstream.

split is the rewriting step. It builds a synthetic history containing only the commits that changed the prefix, and push publishes that history. The rewritten commits get new hashes, so do not split history that other people have already pulled into their own copies.

## Why the prefix matters

Subtree finds earlier merges by scanning history for the prefix it was given, so the path must match exactly across add, pull, and push. Changing the spelling of the prefix between commands can make subtree believe a new import is needed. Choose the prefix once, early, and keep it in a script or a Makefile.

## Commands with a placeholder URL

Vendor a shared library into a subdirectory, squashed to one commit:

```sh
git subtree add --prefix=vendor/logkit https://example.invalid/logkit.git main --squash
```

The URL is a placeholder; substitute the real repository. Later, pull the library's newer commits under the same prefix using the same flags with pull in place of add.

## Before you push

Use --squash consistently. Mixing squashed and unsquashed imports for one prefix makes later merges and splits produce confusing histories.

Subtree push can be slow on a long history, since split walks every commit that touched the prefix. Running it once per release rather than after every small change keeps the cost manageable.

Decide before editing vendored files whether the change belongs to the foreign project at all. Local edits under the prefix are published on the next push that touches it.

## Handling conflicts after a pull

A pull that merges changes under the prefix behaves like an ordinary merge, so conflicts appear in the affected files as usual. Resolve them and commit the merge. If the foreign project rewrote its history, the two sides may reconcile poorly, and a fresh squashed add under a new prefix is often clearer than forcing the merge through.

## Relationship to submodules

Subtree and submodule solve the same problem in opposite ways. A submodule keeps a pointer and requires each clone to fetch the dependency separately. Subtree copies the code into your history, so a clone is complete, at the cost of a larger repository and a more involved history when you contribute changes back.
