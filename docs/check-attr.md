# Querying path attributes with git check-attr

`git check-attr` reports the attributes that apply to a path, as defined by `.gitattributes` files and the attribute configuration in the repository. It is the authoritative way to learn which merge driver, end-of-line rule, or diff driver a file will receive, without guessing from the file's name.

## Where attributes come from

Attributes are read from `.gitattributes` files at the top level and in subdirectories, from `.git/info/attributes`, and from the global attributes file configured for your user. Later and more specific definitions take precedence. Because the result depends on all of these sources at once, reading the rules by eye is error-prone, and the command gives you the resolved answer.

## Asking about a path

Name one or more attributes, or pass `-a` to list every attribute that is set. The output has three columns: the path, the attribute name, and its state. The state is either a value, `set`, `unset`, or `unspecified`. A line reading `unspecified` means no rule applied, which is different from `unset`, where a rule explicitly turned the attribute off.

```sh
git check-attr -a docs/manual.pdf
git check-attr diff merge text src/app/main.js
```

The first command lists everything that applies to the PDF, which often reveals a binary marking that stops line-ending conversion. The second asks about three specific attributes for one JavaScript file.

## Options that change the source

`--cached` consults only the attribute files stored in the index, which matters when the working copy has uncommitted attribute edits you want to ignore. `--source <tree-ish>` evaluates attributes as they were at a given revision. `--stdin` reads paths from standard input, with `-z` for NUL-separated names, which keeps unusual filenames intact in a pipeline.

## Typical uses

Check the result before you blame a diff or merge problem on the wrong driver. If a binary file is being diffed as text, a missing `binary` rule is usually the cause, and the command confirms it in one line.

The `--source` option is useful when reviewing an old commit whose attribute setup differs from today's, because the same file may have been treated differently at the time.

## Checking a whole directory

Passing many paths through `--stdin` produces one line per attribute per path, which suits reviewing a directory. Feed it the output of `git ls-files` and filter for the attribute of interest. The answers match what checkout and diff would do for each file, so the output doubles as a test of your attribute rules before you commit them.

## A worked check on line endings

Suppose a text file is being converted unexpectedly. Running `git check-attr -a` on it lists the `text` and `eol` attributes. A `text` value with no `eol` means Git normalizes line endings using the platform default, which explains why a checkout on another system differs. Setting an explicit `eol` in `.gitattributes` pins the behavior, and check-attr confirms the new value once the rule is committed.

## Mistakes to avoid

Do not expect an attribute to take effect without the rule being committed where Git reads it. An uncommitted `.gitattributes` edit affects the working tree but not every operation, and `--cached` will show the difference.

Do not confuse `set` with a value. Some attributes are boolean flags, while others carry a string, and the output shows the distinction.

Do not forget that a path argument is matched as the file would be in the repository. Passing an absolute filesystem path produces misleading results, so use paths relative to the top of the repository.

Do not rely on attribute lookups for files that do not yet exist. The command still answers from the rules, but the answer describes what the rules say, not what Git has seen for that file.
