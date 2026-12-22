# git status

status reports how the working tree, the index, and HEAD differ from one another, and tells you which files are staged, modified, or not yet tracked.

## Reading the default output

The default layout is a set of sections. Changes to be committed are the staged differences between HEAD and the index. Changes not staged for commit are the differences between the index and the working tree. Untracked files are not known to the index at all. Each section names the file and a hint about the command that would act on it, such as git restore or git add. Ignored files are hidden unless you request them.

When the branch is ahead of or behind its upstream, status says so on its first lines. In a detached state it names the commit instead of a branch.

## Flags that change the view

-s (--short) prints two status columns per file: the first describes the index and the second describes the working tree. -b (--branch) adds a header line with the branch name and tracking information even in short form. --show-stash reports how many entries the stash holds, a reminder that work is parked.

-u (--untracked-files) takes no, normal, or all. The normal setting collapses an untracked directory into one line, while all lists every file inside it, which is accurate but slow in trees with many generated files. --ignored lists files that match ignore rules, which helps when a build directory is unexpectedly missing from a commit.

## Two output styles

Print a compact view with branch information, then the same repository in the form a script should consume:

```sh
git status -sb
git status --porcelain=v2 --branch
```

The first gives a quick glance at what is pending. The second emits one record per changed entry, starting with a line that carries the branch name and the ahead and behind counts.

## Exit status and scripting

The exit status does not report whether the tree is clean, so a script should capture the porcelain output and test whether it is empty. --porcelain=v1 is the older stable format and is also safe to parse. Both porcelain formats avoid the translated and reworded messages that the human output may contain.

## Performance and edge cases

On a very large working tree, the first run after a checkout can take a while because git refreshes the index. A second run is much faster.

A file shown as modified may have only a changed mode bit, for example after a permission change on a shell script. Check with git diff before assuming the contents changed.

Do not treat empty output as proof of cleanliness when ignored files or submodule state matter. Add --ignored and inspect submodules separately in that case.

## Ignored and untracked counts

The --ignored option lists matching files in a separate section, which can be large in a repository with a build cache. Filter with a pathspec to keep the output useful. The listing reflects the current ignore rules, not the rules in force when the files appeared, so a file that became ignored after it was committed still shows up as tracked.

## Operations in progress

status can also report an operation in progress, such as a merge, a rebase, or a cherry-pick, along with guidance on how to continue or abort it. That guidance comes from state files under the git directory, so it appears even when the working tree looks clean. Finish or abort the operation before starting unrelated work.

## Reading the branch header

With --porcelain=v2 and --branch, the header lines name the branch and its upstream, and an ahead and behind pair shows how far the branch has diverged from it. A detached HEAD reports a commit id in place of a name, so any script reading a branch name must handle that case explicitly.
