# git cvsimport: importing a CVS module into Git history

Git cvsimport reads a CVS repository through the cvsps tool, groups its file revisions into changesets, and rebuilds those changesets as Git commits, so a legacy module can move into Git while keeping much of its history.

## Before you start

The command depends on two external tools: a CVS client that can reach the repository, and the cvsps program that groups revisions into patch sets. Install both and confirm they run from the same shell before starting a long import. The CVS root is taken from the `-d` option or from the CVSROOT environment variable, and the module name is the last argument. Imports of large histories can take hours, so run them where a dropped connection will not leave the work half done.

## Basic invocation

The most common form names the root, the target directory, and the module. The `-C` option sets the directory that will receive the new Git repository, and creating a fresh directory first keeps the import separate from anything else. The verbose option prints each changeset as it is converted, which gives you a rough sense of progress and makes a failure easier to locate.

```sh
git cvsimport -v -d :pserver:anon@cvs.example.org:/srv/cvs -C legacy-import trunkmod
```

## Author mapping

CVS records authors as short login names, while Git stores a name and an email address. The `-A` option reads a file that maps each login to a full identity, one mapping per line in the form of login, equals sign, then name and address in angle brackets. Without a mapping, the commits will carry the raw login names, which is accepted but less useful for blame and for search by author. Build the file from the list of logins that the import reports before running it again.

## Resuming and incremental runs

The `-i` option imports only changesets that are newer than the last run, which turns a repeated import into a quick update. This works well for a transitional period when the old CVS module still receives changes and the Git copy must follow it. Take care that the target directory is the same one used before, because the tool stores its state there and a new directory starts from nothing.

## Options that change content

The `-k` option disables keyword expansion, so that CVS keyword markers such as revision identifiers are kept as they were stored. Without it, the tool reproduces the expansion rules that CVS applies at checkout, which can differ from the raw text in a Git history. The `-o` option names the branch that holds the imported trunk, since the default name may clash with a branch you already use. The `-r` option adds a prefix to the names of remote-tracking branches created during the import.

## Known gaps

Vendor branches, unusual tag structures, and binary files with keyword expansion are the areas where the import is least faithful. Renames are inferred from matching content rather than recorded, so a file moved across directories may appear as a deletion and an addition. Review the imported history on a few representative paths before you rely on it, and keep the original CVS server available until you are satisfied.

## After the import

Once the history looks right, the new repository can be pushed to a server that Git users share, and the CVS module can be frozen. Keep a copy of the import directory and the author mapping file, because a future re-import will need the same mapping to produce matching identities.
