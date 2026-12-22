# Comparing unmerged commits with git cherry

`git cherry` lists the commits on one branch that are missing from another, and it marks each one according to whether an equivalent change already exists in the upstream. It answers "which of my commits have already been applied under a different hash", a question that comes up after rebases, cherry-picks, and squash merges.

## How equivalence is decided

The comparison is made on patch content rather than on commit identifiers. Git computes a patch ID for each commit, which summarizes the diff while ignoring line numbers and whitespace layout, and then matches patch IDs across the two sides. Two commits that carry the same change produce the same ID even when their parents, messages, or timestamps differ. That is why a commit cherry-picked onto another branch still shows up as already present.

The check has limits. A commit that was edited while being applied elsewhere has a different patch ID, so it appears as missing even though the intent is the same. Read the results as strong evidence, not as proof.

## Output

Each line begins with a sign. A plus means the commit has no equivalent in the upstream, so it is still pending. A minus means an equivalent exists there, so it has effectively been applied. The commit identifier follows, and with `-v` the subject line is added. Commits that appear with minus signs are the ones that can be dropped from a branch without losing content.

```sh
git cherry -v main feature/cache-eviction
```

Suppose the output begins with a minus line for an old fix and then plus lines for two newer commits. The fix can be left behind on the branch during a rebase, while the two plus commits are the real remaining work.

## Choosing the arguments

The first argument is the upstream, and the second is the branch to examine. If you omit the second, it defaults to HEAD. If you omit both, Git uses the configured upstream of the current branch, which is convenient in a tracking setup. A third argument limits the walk to commits reachable from a given point, which speeds up the check on long histories.

`--abbrev` controls how many characters of each identifier are printed. The default is adequate for reading, and a longer value is useful when the output feeds another script.

## Reading a long output

Lines appear in the order the walk produces them, which is oldest first. A run of minus lines at the start is usually a sequence already merged upstream, and the first plus line marks where new work begins. The number of plus lines is the count of commits with no counterpart, a quick measure of how much a rebase will rewrite.

## Using it before a rebase

Running cherry before rebasing onto the upstream predicts which commits will be dropped as already applied. Rebase skips such commits through the same patch-ID comparison, so the prediction and the result should agree. A mismatch usually means one side was edited after the pick, which is worth a look before accepting the rebase.

## Mistakes to avoid

Do not treat a plus line as a reason to keep a commit. It means only that no equivalent was found, and the commit may have been superseded by a different design.

Do not interpret the command across branches that have diverged in unrelated ways. Patch IDs compare content, so large refactors can hide equivalences or invent false ones on common lines.

Do not drop commits solely on minus signs without reading them. Confirm that the upstream version is complete and not a partial application of the same idea.

Do not run it on a branch with uncommitted work and expect the uncommitted changes to appear. The command reads committed history only.
