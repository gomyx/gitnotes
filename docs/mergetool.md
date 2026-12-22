# git mergetool: stepping through unmerged paths with an external resolver

git mergetool walks the list of unmerged paths left by a failed merge or rebase and opens each one in a graphical or terminal program configured for three-way resolution, so you can settle conflicts without editing conflict markers by hand.

## What it launches

For each conflicted file, the command prepares the local, base, and remote versions, starts the configured merge program on them, and then waits for that program to finish. When the program exits successfully, the command stages the merged file and moves to the next path. If the program exits with an error, the path stays unresolved and the command asks whether to continue. The program itself is chosen through configuration, not by the command, so the first step on any machine is to name a tool.

## Configuration

The merge.tool setting selects the default program, and the value must match one of the names git knows about. The --tool-help option lists the names it recognizes on the current system, which is more reliable than guessing. Several related settings change behavior: mergetool.keepBackup controls whether a copy of the original conflicted file is kept with an extra suffix, mergetool.keepTemporaries keeps the intermediate files the command produces, and mergetool.prompt controls whether the command asks before each file.

```sh
git mergetool --tool-help
git config --global merge.tool <tool-name>
git config --global mergetool.keepBackup false
```

The placeholder in the second line stands for a name from the help listing. The third line stops the backup copies from accumulating in the working tree.

## Choosing paths and tools

Naming paths on the command line limits the session to those files, which is useful when most conflicts are already settled and you only need to revisit a few. The -t option selects a tool for a single run without changing the saved configuration, and -y skips the prompt before each file. The -g option switches to the graphical variant of the tool when the configuration defines one separately. Because -y accepts every file without a pause, it suits cases where the tool has already been checked on a sample conflict.

```sh
git mergetool -t <tool-name> -- src/parser.c src/lexer.c
```

## Working habits

Run the command only after git status shows the paths you expect, so you know the list it will walk. Between files, check the staged result with git diff --cached, since a tool can exit cleanly while producing output you did not intend. If you abandon the session, the merge is still in progress, and you can resume with more mergetool runs or abort with the abort option of the original command.

Leave the backup setting at its default while you are learning a tool, since the original conflicted text stays available if a resolution goes wrong. Turn backups off only after you trust the tool on your own repositories.

## Mistakes

Assuming the program is installed because it appears in the help listing is a mistake; the listing names supported tools, not installed ones. Running the command in a repository with no conflicts does nothing useful and sometimes confuses people who expected a prompt. Finally, leaving backup files and temporaries in the tree after a session creates clutter that can end up in a commit, so review untracked files before staging anything after a conflict session.
