# git rev-parse: turning revision names into object IDs and reporting repository facts
rev-parse converts any revision expression into a full object name and can also report facts about where the repository and its working tree live.
Scripts depend on it heavily, because it gives a single, unambiguous answer to questions such as which commit a branch currently names or whether the current directory sits inside a working tree. The sections below cover name resolution, the repository query flags, verify mode with its exit status, and a worked example.

## Resolving names
Any expression Git understands as a revision can be passed in: a branch, a tag, a short hash, a relative form such as HEAD~3, or a reflog entry such as HEAD@{2}. The default output is the full object name. --short shortens it to the minimum unique length, and --abbrev-ref prints a symbolic name when the argument is a branch or remote-tracking reference.

The @{upstream} form resolves to the remote-tracking branch configured for the current branch. It fails cleanly when no upstream is set, which makes it a reliable test for that condition.

## Repository queries
These flags print facts rather than names:

- --show-toplevel prints the absolute path of the working tree root
- --git-dir prints the location of the git directory, which differs for worktrees and submodules
- --is-inside-work-tree prints true or false
- --is-bare-repository prints true or false
- --show-prefix prints the path of the current directory relative to the top of the working tree

## Verify mode
--verify requires its argument to resolve to exactly one object and fails otherwise. Adding -q suppresses the error message and leaves the exit status as the signal, which suits conditionals in scripts. Without --verify, an unknown argument is printed back unchanged, which can hide a typo in a script that expects an object name.

## Worked example
Read the current commit only if one exists, report the upstream if there is one, and print the root of the working tree:

```sh
sha=$(git rev-parse --verify -q HEAD) || echo "no commits yet"
git rev-parse --abbrev-ref --symbolic-full-name @{upstream} 2>/dev/null || echo "no upstream"
git rev-parse --show-toplevel
```

On a fresh repository the first line falls through to its message, because HEAD names no object. The second line shows the upstream's short name when a tracking branch is configured. The third prints the directory that holds the working tree, regardless of the current subdirectory.

## Scripting cautions
Short names are convenient for people but not for tools, because their length depends on the number of objects in the repository and can change over time. Scripts that store identifiers should keep the full form. The output of --abbrev-ref is also a display string, so it should not be used as an unambiguous reference when a branch and a tag share a name.

## Mistakes to avoid
- Omitting --verify in a script and then passing an invalid name, which prints the name back and makes the script continue with a bogus value.
- Treating a non-zero exit from the upstream query as a fatal error when it only means no upstream is configured.
- Using --show-toplevel inside a bare repository, which has no working tree to report.
- Comparing short identifiers across machines. Lengths differ by repository size, so compare full names.
- Forgetting that --git-dir can return a relative path in some contexts. Resolve it to an absolute path before using it as a location.

For a quick sanity check in a new script, run `git rev-parse --is-inside-work-tree` first. If it prints false or fails, the later queries will not return what the script expects.
