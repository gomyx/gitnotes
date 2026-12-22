# git grep

git grep searches the text of files that a repository tracks, either in the working tree, in the index, or inside any commit you name, and prints each hit with its path and line number.

## Choosing the source

With no revision given, git grep reads tracked files from the working tree, so uncommitted edits are included. The --cached flag switches the search to the index, which holds what the next commit would contain. Passing a revision such as a branch, tag, or commit searches that snapshot instead, and it reads the object store directly, so no checkout of that revision is needed. The --untracked flag adds files git does not yet track, and --exclude-standard keeps .gitignore rules in force while doing so. The --no-index flag turns the command into a plain search over any directory, which is handy outside a repository.

## Matching behavior

The default pattern syntax is a basic regular expression, where characters such as + and ? are literal unless escaped. The -E flag selects extended syntax, -F treats the pattern as a fixed string, and -P uses Perl-compatible rules when the build supports them. Case folding comes from -i, and -w requires matches to sit on word boundaries. The -v flag inverts the selection, -l prints only file names, and -c prints a count per file. Use -e when the pattern itself begins with a dash. Binary files are skipped unless -a is given, and -I skips them without comment.

## A worked search

The next line finds a function name in a release tag, prints line numbers, and limits the search to one directory:

```
git grep -n 'parse_config' v2.0 -- src/
```

Output lines begin with the revision name, followed by the path, the line number, and the matching text. Because the revision was named explicitly, the same line may appear in several results if the function was copied between directories at that point in history.

## Traps

The most common slip is omitting the double dash before a pathspec. When a path has the same spelling as a branch or tag, git grep may treat it as a revision and report a confusing error or search the wrong snapshot. Writing -- first removes the ambiguity.

Another surprise is the default exclusion of untracked and ignored files. A build artifact or a new file that has not been added will not appear in results unless you pass --untracked. Submodule contents are likewise absent until you add --recurse-submodules.

Finally, do not confuse the basic-regex default with the extended syntax you may use in other tools. A pattern like 'a|b' matches the literal text, not an alternation, unless you select -E.

## Context and output for tools

The -A, -B, and -C options print lines after, before, or around each match, which helps when one matching line does not explain the surrounding code. The -p option shows the name of the enclosing function for each hit, a convenience in C-like sources. For scripts, -z places a NUL byte after each file name instead of a colon, so paths containing unusual characters survive intact when another program reads the results.

## Reading the result

When a search returns nothing, the exit status is 1, which scripts can test directly. A status of 0 means at least one match was printed. The -q flag suppresses all output and reports only the status, which suits a conditional in a shell script where the matching lines themselves are not needed. Combining -q with a pattern that you expect to be absent is a tidy way to assert that a deprecated name has been removed from the tree.
