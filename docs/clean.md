# git clean: removing untracked files from a working tree

Git clean deletes files that the index does not know about, and it touches nothing that is already tracked, which makes it useful for returning a checkout to a pristine state after builds or experiments.

## What gets deleted by default

Without extra flags, git clean removes only untracked files at the top level and below it, and it leaves untracked directories alone. Files that match an ignore rule are also left in place, because git treats them as intentionally out of scope. Tracked files, even ones you have modified, are never touched by this command. That separation is the main reason people trust it, and it is also why a surprising leftover can survive a clean: a directory full of stray output will stay until you add the directory flag.

## Flags that widen or narrow the scope

The directory flag `-d` extends the deletion to untracked directories, including nested ones that contain only untracked content. The flag `-x` also removes ignored files, which means build products and local configuration files that your ignore rules hide will go too. The flag `-X` is the narrower sibling: it removes only ignored files and leaves ordinary untracked files alone. The `-e` option takes a pattern and protects matching paths for that run without editing any ignore file. The `-i` flag opens an interactive prompt where you can choose entries one by one, which is slower but harder to get wrong on a large tree.

Git refuses to run at all unless you pass `-f`, because the default configuration sets `clean.requireForce` to true. Treat that refusal as a safety check rather than an obstacle to route around by reflex.

## Preview before deleting

The dry-run flag `-n` prints every path that would be removed and changes nothing. Running it first is a habit worth keeping, particularly before combining `-x` with `-d`, since that pair reaches into the most files. The output lists paths relative to the directory you are in, so running the command from a subdirectory limits the effect to that subtree.

```sh
git clean -n -d          # preview untracked files and directories
git clean -f -d          # delete them for real
git clean -n -x -d       # preview again, this time including ignored files
```

## Config that protects the command

Two settings are worth knowing about. The `clean.requireForce` setting, which is true unless you change it, governs whether `-f` is mandatory. Setting it to false removes that guard for every repository on the account, so it is better left alone in shared machines. There is no config setting that makes git clean ask for confirmation by default, so the interactive mode and the dry run are the only built-in brakes.

## Mistakes that cost work

The most common error is running `git clean -fdx` in a directory where someone kept a local `.env` file or an unpacked dataset in an ignored path. Those files are not in history and cannot be recovered by git. A second mistake is assuming that `git stash` protects untracked files; it does not, unless you pass `--include-untracked` when stashing. A third is forgetting that git clean follows the current directory: running it from the wrong level can remove more or less than intended, so check `pwd` before a destructive run.

Pairing the dry run with a later real run is the safest rhythm, because the two commands apply the same rules. If their lists disagree, the difference almost always comes from a file that appeared or vanished between the two invocations. The quiet option, short form -q, suppresses the list of removed paths, which suits scripts but removes the only record of what was deleted.
