# Explaining ignored paths with git check-ignore

`git check-ignore` tells you whether a path is excluded by the ignore rules and, when asked, which rule excluded it. It is the quickest way to answer "why is Git not seeing my file" without reading every `.gitignore` in the tree by hand.

## Exit status and output

For each path given, the command exits with status 0 if the path is ignored and 1 if it is not. Errors use a higher status. Because of that contract, it works well in shell conditionals. Plain output prints only the paths that are ignored. Adding `-v` changes the output to show the source file, the line number, the pattern itself, and the path, which is the form to use when debugging.

```sh
git check-ignore -v build/output/app.bin
```

A typical line reads like `.gitignore:14:build/  build/output/app.bin`, which names the file, the line that matched, and the path tested. The rule is then one edit away from being corrected.

## Non-matching paths

`-n` extends the output to cover paths that are not ignored, and it pairs with `-v` to show a blank pattern for each one. This is useful when you have a list of files and want to see which of them would be swept up by a broad rule. Without `-n`, paths that are not ignored simply produce no output, which can be mistaken for an error.

## Tracked files

A rule in `.gitignore` never hides a file that is already tracked, and by default `check-ignore` respects that. The consequence is that a file you expect to be ignored will be reported as not ignored, even though the pattern matches it, because Git still tracks it. To test the pattern on its own, pass `--no-index`, which disregards the index. That answers the question about the rule rather than the current state of the repository.

## Feeding paths in bulk

`--stdin` reads paths from standard input, one per line, and `-z` switches the separator to NUL, which handles names containing newlines. Combined with `find -print0`, this checks a whole tree in one invocation and avoids starting a process per file.

Piping `find . -name '*.log' -print0` into `git check-ignore -z --no-index --stdin -v` checks a whole tree in one invocation.

## Exit codes in scripts

Because the status is 0 for ignored and 1 for not ignored, a guard that must stop on an accidentally ignored path can be written as a negated conditional. Other failures, such as a path outside the repository, return a different status. Scripts should treat any value beyond 0 and 1 as a fault rather than as a negative answer.

## Working with nested ignore files

Each directory may hold its own `.gitignore`, and the nearest file wins when patterns conflict. The `-v` output names the file that matched, so you can see at a glance whether a surprising exclusion comes from a deep file or from the root. The `.git/info/exclude` file is also consulted and is the right place for rules that should stay local to one clone.

The same `-v` output also helps when a rule seems to be ignored for no visible reason. Running the check on a single representative path usually reveals the matching line at once, which is faster than reading each ignore file by hand.

## Mistakes to avoid

Do not conclude from silence that a path is tracked or untracked. Silence means not ignored, and that is all the command reports.

Do not forget that `.gitignore` patterns apply relative to the file that contains them. A pattern in a subdirectory's ignore file does not reach the top level.

Do not use `--no-index` to decide whether a tracked file is safe to commit. It answers the pattern question only, and tracked content is committed regardless of the rule.

Do not assume a pattern is wrong because it appears to match nothing. Check that the path you pass is relative to the repository root, since absolute paths and paths through symbolic links can fail to match.
