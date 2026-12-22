# git sh-i18n--envsubst: the internal variable substitution helper behind localized shell messages
sh-i18n--envsubst is an internal helper compiled into git that expands dollar-sign variable references in a template, and it stands in for the envsubst utility on systems that lack one.
Nothing in day-to-day use calls it directly. It exists so that the shell scripts shipped with git can produce translated messages with substituted values on any platform. The sections below explain why it exists, what its interface looks like at the level that matters to a reader, how to find the script that uses it, and the reasons not to depend on it.

## Why it exists
Several of git's scripted commands print messages that must be translated and contain runtime values such as file names or counts. The translation step produces a template with placeholders, and something has to fill those placeholders in. Relying on an external utility would add a dependency that not every system provides, so git includes a small built-in replacement.

The shell library that handles these messages falls back to this helper when no external utility is found. On systems that do have the utility, the external program is used instead, and the helper stays unused.

## Interface
The helper reads a template and writes the result with each named variable replaced by its current value from the environment. A list of variable names limits which references are substituted, so text that merely looks like a placeholder is left alone. Because the set of accepted arguments follows the external utility's conventions, the list is passed in the same dollar-prefixed form.

The exact flags are internal and may change between releases without notice, so treat this description as a guide to purpose rather than a stable contract.

## Finding the caller
To see where the helper is used, locate the installed shell library in the directory git reports as its execution path. The library is the file that defines the message function, and a search for the helper's name inside it shows the fallback branch.

```sh
grep -n 'sh-i18n--envsubst' "$(git --exec-path)/git-sh-i18n.sh" 2>/dev/null
```

If the grep prints nothing, the library is installed elsewhere on this system or the build omits it. Either way, the output of the search is the authoritative answer for the installed version, which is more reliable than any copy of the source reproduced in a document.

## Why not to depend on it
The helper is not part of the public command set. Its name carries a double hyphen, which by convention marks an internal entry point that git's own scripts may call, but no external caller should rely on. A script written against it can break in a later release with no deprecation period.

When a script needs template expansion, use the external utility if it is installed, or write the substitution with the shell's own parameter expansion. Both approaches are stable across versions, and neither depends on git's internals.

## Mistakes to avoid
- Calling the helper from a script and assuming its arguments will not change. They are internal, so they can change.
- Using it to process untrusted templates. It expands variables from the environment, so a template can read values the caller did not intend to expose.
- Reading the helper as a general text tool. It only does variable replacement, not conditionals or loops.
- Assuming its presence means the external utility is absent. Both can exist; the shell library chooses one based on what it finds.
- Editing the installed library to change the fallback. Upgrades overwrite the change, and the problem it solves returns.

If message output looks untranslated or contains literal placeholders, first check whether the external utility is installed and on the search path, since that is the common cause of a placeholder being printed as is.
