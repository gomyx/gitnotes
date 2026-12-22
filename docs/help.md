# git help

git help opens the documentation for a git command, a guide, or a configuration topic, and it can print a list of every command the installation provides.

## Choosing how the page opens

By default the manual page is shown through the system's man viewer. The -i flag opens the info version instead, -m forces the man page explicitly, and -w hands the page to a web browser. The web option depends on a browser being configured for the help system, which is controlled by the help.browser setting. When nothing suitable is configured, prefer the man or info forms, which need no browser at all.

## Listing what is available

The -a flag prints every command the installation knows, grouped by category. Two companion switches refine that list. The --external-commands option includes programs that ship as separate executables rather than built-in subcommands, and --aliases includes any aliases defined in your configuration. Both are on by default with -a, so they matter mainly when you want to suppress them. The --verbose flag adds short descriptions next to each name, which makes the output useful for finding a command whose name you have forgotten.

## Topics other than commands

Some questions are not about a single command. The -g flag lists the conceptual guides, such as the one describing everyday workflows and the one covering the repository internals, so you can read them in order. The -c flag opens the reference for configuration variables, which is the place to look up what a key such as core.autocrlf actually does. The --user-interfaces and --developer-interfaces flags point to documents that describe the command-line surface and the plumbing layer separately.

## Example

To read the rebase manual page in a browser window, with the help system already configured for one, run:

```
git help -w rebase
```

Pass a command name without any leading dashes. The help system resolves the name, opens the matching page, and returns you to the prompt once the viewer has started.

## Common confusion

Running git rebase --help and running git help rebase produce the same page, so the two forms can be used interchangeably. The short form -h behaves differently: it prints only the usage synopsis and option names to the terminal, which is faster when you just need a flag spelling.

Aliases complicate lookups. If you have defined an alias with the same name as a built-in command, the result depends on how the alias was written, and some installations resolve it to the underlying command while others show the alias itself. If a page looks unexpected, run git help -a and check whether an alias is shadowing the command.

A third trap is pager interference. Pages are displayed through a pager, so a long manual page can leave you at a colon prompt. Press q to leave the pager. Piping the output to another program disables the pager, so git help -a | grep stash gives you a plain list to search.

## External commands and aliases in detail

A program named git-something placed on the search path behaves as a subcommand even though git ships no built-in for it. Those external programs are what the external-commands switch reveals in the listing. Aliases are a separate mechanism defined in configuration, and they appear under the aliases switch. Seeing both lists side by side tells you whether a command you typed is built in, supplied by a helper on the path, or a shortcut you defined yourself.

## Keeping up with the installation

The documentation matches the version of git that is installed, not the latest release published elsewhere. When a flag is described on a page but rejected by your command, check the version first with git --version. Options added in a recent release will be missing from older installations, and the page itself will say nothing about that difference.
