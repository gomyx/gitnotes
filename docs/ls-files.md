# git ls-files

ls-files prints the paths recorded in the index, and with selector flags it can also report untracked, modified, deleted, or ignored files found in the working tree.

## Default behavior

With no flags, the command lists cached entries, meaning files the index tracks. The -c flag names that default explicitly. The output is a plain list of paths relative to the current directory, not to the repository root, so running it from a subdirectory shows only the files beneath that subdirectory. Because it reads the index rather than the commit history, it reflects what is staged, including files added but not yet committed.

## Selecting other categories

Several flags widen the output to cover different states. The -d flag shows tracked files that have been deleted from disk, and -m shows those whose contents differ from the index. The -o flag lists untracked files, and -i lists ignored ones. The -s flag prints the mode, object name, and stage number before each path, which is useful for scripts that compare blobs. The -u flag lists unmerged entries during a conflicted merge, and -k shows files on disk that stand in the way of something the index wants to write.

The -t flag prefixes each line with a single letter giving the file's status, and -v does something similar with lowercase letters for files marked assume-unchanged. The -f flag is the lowercase counterpart for files covered by the filesystem monitor. The --eol flag shows the line-ending style of each file, which helps when diagnosing mixed line endings.

## Example

Listing untracked files while respecting ignore rules is probably the most common use:

```
git ls-files -o --exclude-standard
```

The --exclude-standard flag reads .gitignore, .git/info/exclude, and the global exclude file, so the result omits anything those rules already hide. Without it, the -o listing includes build products and editor backups alongside genuinely new source files.

## Parsing the output

File names can contain spaces, tabs, or newlines, and a plain text listing cannot represent those reliably. The -z flag separates entries with a NUL byte instead, which pairs well with xargs -0 or a similar consumer. Scripts that process untracked files should almost always use -z for that reason.

The --directory flag collapses untracked directories into a single entry ending in a slash, which keeps large unfamiliar trees from flooding the output. Combine it with -o when you only want to see which top-level folders are new.

## Staged versus committed content

Staged files appear in the default listing because they are in the index, and a commit made from them later shows the same paths through ls-tree. Comparing the two outputs reveals additions that have not yet been committed. The -s switch, which prints object names, makes such comparisons exact, because an object name changes whenever the content does.

## Pitfalls

A surprising amount of output comes from forgetting the ignore switch. Running -o alone lists every untracked file, including those .gitignore hides, so build products and dependency folders crowd out the source files you were looking for. Pairing it with --exclude-standard keeps the listing aligned with what git status reports.

Another trap is expecting ls-files to reflect the last commit. It reads the index, so a file staged a moment ago appears even though no commit contains it yet. For a view of committed content, use git ls-tree on the commit instead.

Remember also that the -x and -X options add exclusion patterns on the command line. They apply only to this run, which makes them handy for a one-off filter but a poor substitute for updating .gitignore when the exclusion should persist.
