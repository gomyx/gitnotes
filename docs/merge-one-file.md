# git merge-one-file: the per-path helper that resolves trivial merges

git merge-one-file is the helper program that git merge-index runs against each unmerged path, settling the easy cases automatically and leaving the difficult ones in conflict for a person to finish.

## Trivial cases it handles

The helper looks at the three stored versions of a path and decides whether one of them can be chosen without reading the contents. If the two sides made the same change, it keeps that change. If only one side changed the file relative to the base, it takes the changed version. If the file was deleted on one side and left unchanged on the other, it applies the deletion. A mode change on one side is carried over when the content is unchanged. Only if both sides altered the content differently does the helper fall through to a content merge, and that is the point where it may leave conflict markers.

The helper does not run rename detection. A renamed path whose other side was edited reaches it as a separate delete and modify pair, so a rename-aware merge must be used when that situation matters.

## Arguments

The helper is called with seven positional arguments: the object name of the base stage, the object name of the current stage, and the object name of the other stage, followed by the path, then the modes of those three stages. An empty object name stands for a stage that does not exist, such as an added file that has no base. Because the arguments are positional, a wrapper that calls the helper directly must keep this order. When the helper is run through git merge-index, the command supplies the arguments itself, so a person normally never types them.

## Invocation

```sh
git ls-files -u src/
git merge-index git-merge-one-file src/config.c
git diff --name-only --diff-filter=U
```

The first command shows the stages that exist for paths under src/. The second runs the helper for one path. The third lists anything still unmerged after that, which tells you whether a human decision is still required.

Running the helper directly is mostly useful for reproducing the resolution of one path. Keep such runs in a scratch repository rather than the one under active work, since the helper writes to the index and the working tree.

## Exit status and output

A zero status means the helper resolved the path, and it has already updated the index and the working tree. A non-zero status means the path was left conflicted, and the working tree copy may contain markers in the standard format. The helper writes diagnostic text to standard error, which the surrounding command passes on unless quiet mode is in effect, so a script that wants to show only the final state should read the status and the index rather than parsing that text.

The helper runs once per path, so a repository with many conflicted paths produces one diagnostic for each unresolved file. Counting diagnostics is a rough guide to what remains; the unmerged listing from ls-files is the reliable measure.

## Pitfalls

Running the helper on a path that has no unmerged stages will not produce a useful result, and it can overwrite a working copy that was edited by hand. Treating a zero status as proof that the merged content is correct is also a mistake: the helper resolves trivial cases only, so a clean status means no textual conflict, not that the combined code compiles. Finally, the helper is an implementation detail of the merge machinery, and its behavior on unusual inputs such as symbolic links or submodule entries is less predictable than its behavior on ordinary text files.
