# Importing quilt series with quiltimport

`git quiltimport` turns a quilt patch series into a sequence of commits on the current branch, creating one commit for each patch listed in the series file, in the order the file gives.

## Input layout

Quilt keeps its state in a directory of patch files and a plain text `series` file. Each line of the series names one patch, and the order of those lines is the order in which the patches are applied. The importer reads that file, applies each patch to the working tree, and commits the result, using the header of each patch for the author, date, and commit message. Patches whose headers lack that information still import, but their commits take the importing user as author, so check the log afterwards if provenance matters.

By default the importer looks for a `patches` directory and a `series` file inside it. The environment variables `QUILT_PATCHES` and `QUILT_SERIES` supply other locations, and the command-line options override both, which keeps the import predictable in scripts.

## Options

`--patches <dir>` names the directory holding the patch files, and `--series <file>` names the series file if it is not inside that directory. Those two options cover the common layouts found in packaging trees, where the series file is often sitting beside the patches rather than in a separate location. Consult the command's built-in help for the exact list supported by your installed version, since the set of options has changed over time.

## Worked example

The following imports the patch series shipped with a packaging tree and then shows the five most recent commits so that you can confirm the import ended where you expected:

```shell
cd ~/src/kernel-backports
git checkout -b imported-series
git quiltimport --patches debian/patches --series debian/patches/series
git log --oneline -5
```

Creating a separate branch first is worth the extra step. The import adds commits to whatever branch is checked out, and a branch you can discard keeps the mainline clean if the import turns out to be wrong.

## Limits

The import requires a clean working tree, because it must check out and modify files as it goes. Stash or commit local changes before starting. If a patch fails to apply, the import stops at that point, leaving the earlier patches committed and the failing one partly applied in the working tree. Fix or skip the patch by hand, then continue from where the import stopped rather than restarting it, since restarting would apply the earlier patches a second time.

Series files sometimes contain comment lines or options that quilt itself understands but the importer does not. Read the series before running the import, and compare the number of commits produced against the number of patches listed, so that a silently skipped entry does not go unnoticed.

Patch metadata deserves attention before you rely on the result. Each commit's author, date, and subject come from the patch header, and hand-written patches often have no author line. When a header is missing, inspect the commit with `git log --format=fuller` to see which author was recorded, and amend the commit if the attribution is wrong. That format lists both author and committer, so you can tell whether the importing user was recorded in place of the patch's real author.

Test the series in order as well. Build or run the tests at each commit, not only at the tip, because an intermediate commit can fail even when the final state passes. `git rebase --exec` on a scratch copy of the branch is a convenient way to do this. Keep the imported branch as the reference, and push a cleaned version under a different name so the original series stays available for comparison.

Finally, quiltimport does not manage quilt state in the source tree. It reads the series and writes commits, and it leaves the patch directory untouched. Changes you make to the imported code are not written back into quilt's patch files, so if the packaging needs them, regenerate the patch files from the verified commits.
