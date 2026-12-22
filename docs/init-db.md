# git init-db

init-db is an older name for git init that still works, kept so that scripts written long ago continue to run.

## Status of the name

The subcommand is a compatibility alias. Its usage text is the same as git init, and it accepts the same switches, including --bare, --template, --separate-git-dir, --shared, -q, -b, --object-format, and --ref-format. Running it creates or reinitializes a repository in exactly the way git init does. Nothing about the result differs, so the only reason to keep using it is inherited scripts that you have not yet updated.

## Why it still exists

Early versions of git used a separate program for creating repositories, and many tutorials, build recipes, and provisioning scripts still call it. Removing the name would break those callers without warning, so it remains in the distribution as a wrapper around the current command. Treat it as a historical spelling rather than an interface you should adopt in new work.

## Finding callers

When you inherit a project, a quick search reveals whether anything depends on the old name. Look through shell scripts, Makefiles, and continuous integration definitions for the literal word. A recursive search of the source tree is usually enough, and the results tell you which files to change when you decide to retire the alias.

The same search should be run against any repository-creation wrappers your team maintains, because those often call the old spelling internally. Updating them once is cheaper than tracking down each caller individually later.

## Replacing it

The replacement is direct. Every invocation of init-db can be rewritten as git init with the same arguments, and the flags carry over unchanged. A bare mirror created by the old spelling is identical to one created by the new spelling, so existing repositories need no migration. Only the command text in your scripts changes.

When rewriting, read each call to see whether it depends on the current working directory. The old name created the repository in the directory it was given or in the current directory when none was named, and the new name behaves the same way. The rewrite is therefore a text substitution and not a logic change, which keeps review simple.

## Checking your installation

The list printed by the builtins option of the list-commands switch includes init-db on current installations. Searching that list is a reliable way to learn whether a given machine still provides the alias before a script depends on it. The check takes a moment and avoids surprises when a script runs on a host you do not manage.

## Pitfalls

Because the two names are interchangeable, it is tempting to assume that init-db offers some extra behavior, such as creating a repository under different defaults. It does not. If a script seems to misbehave after the switch, look at the arguments and the environment rather than the command name.

Another pitfall is leaving the alias in new documentation. Readers who see the old name will copy it without knowing it is a compatibility spelling. Writing git init in every example avoids that confusion and matches what current help output describes.

Finally, remember that reinitializing an existing repository is safe in either spelling. Existing objects and references are kept, and the command does not rewrite history. The concern with running it is always the directory chosen, not the name used to invoke it.
