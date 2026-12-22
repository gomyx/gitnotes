# git init

Running git init turns a directory into a repository by creating the .git layout, and it is harmless to run again in a directory that already holds one.

## What appears on disk

The command creates a .git directory containing a HEAD file that points at the first branch, a config file holding repository settings, an objects directory for stored content, and a refs directory for branch and tag names. Nothing is committed. The repository starts empty, and the first commit is yours to make. When run inside a directory that is already a repository, the command leaves existing objects and refs alone and reports that it reinitialized the repository.

## Naming the first branch

The initial branch name comes from the -b option or its long form --initial-branch. Passing -b main sets HEAD to refer to main before any commit exists, which avoids renaming later. Without the option, git uses the default from its configuration, and that default may differ across installations. Choosing the name explicitly keeps scripts and team conventions predictable.

## Bare repositories and shared setups

The --bare switch creates a repository with no working tree, which is the usual shape for a server copy that others push to. The directory itself then holds the repository contents, with no nested .git. For teams sharing a repository on one machine, --shared adjusts file permissions so that several users in a group can write to it. The --separate-git-dir option places the repository data elsewhere and leaves a small pointer file in the working directory, which can be handy when the project lives on a volume that should not hold version data.

## Example

The next command creates a project directory with main as its first branch and prints only essential output:

```
git init -q -b main project-notes
```

The -q flag suppresses the usual confirmation line. The directory is created if it does not exist, and the resulting repository is ready for git add and git commit.

## Choices that stick

Some settings can be changed later, while others are fixed at creation. The object format, selected through --object-format, determines the hash algorithm for every object the repository will ever store, and converting a repository to a different format requires creating a new one and migrating content. The ref format, chosen with --ref-format, behaves similarly. Decide these deliberately rather than accepting whatever a template suggests.

Templates also matter. The --template option supplies a directory whose contents are copied into the new .git directory, which is how teams distribute shared hooks or sample configuration. Check what the template contains before trusting it, because any hook it installs will run on your commits.

## Checking the result

Inspect what was created by asking for HEAD's target. The command git symbolic-ref HEAD prints the full name of the branch the first commit will create, which confirms the -b choice without making any commit. A repository created with --bare reports the same thing, but it has no working files beside the database.

## Mistakes

Running the command in the wrong directory is the most common error. It does not ask for confirmation, so creating a repository one level too high can capture unrelated files later. Run pwd first, or give an explicit directory argument.

Combining --bare with a working tree expectation is another trap. A bare repository has no files to edit, so attempts to run git add in it will fail. Clone it or add a worktree when you need one.

Finally, the reinitialization message can look alarming to someone who expected a fresh start. It is safe: existing history stays intact. Only removing the .git directory discards it.
