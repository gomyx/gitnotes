# git difftool: handing a diff to an external visual program

`git difftool` runs an external comparison program for each changed file instead of printing a text diff, so you can review changes in a graphical or side-by-side tool you already trust.

## How it chooses a program

The command reads the `diff.tool` setting to pick a default, and each tool is described by a `difftool.<name>.cmd` entry that says how to launch it. The `-t <tool>` option, also spelled `--tool=<tool>`, overrides the default for one invocation. The `--tool-help` option lists the tools Git knows about on the current system, which is the quickest way to confirm a name before relying on it.

The `-g` option, or `--gui`, selects the graphical variant when one is configured. Without it the command uses the terminal-oriented tool. Setting `difftool.guiDefault` changes the default between the two behaviours without requiring the flag every time.

## Controlling the prompts

By default the command asks for confirmation before opening each file, which is a safeguard when a large change touches many paths. The `-y` option, also spelled `--no-prompt`, skips those questions and launches the tool for every file in turn. The `--prompt` option restores the questions if a configuration has turned them off. The `difftool.prompt` setting controls the same behaviour persistently.

The `-d` option, or `--dir-diff`, hands the whole set of changes to the tool in one session. Many visual tools can show a directory comparison, and this option lets them do so instead of opening a window per file. It is worth trying on large refactors.

Arguments after the options follow the same rules as `git diff`. You can name a commit, a range, or a set of paths, and the command limits itself to what those arguments select.

## Worked example

```
$ git difftool --dir-diff -t meld main...feature -- src/
```

This opens one directory comparison of everything under `src/` that changed on `feature` since it diverged from `main`. The three-dot range keeps later work on `main` out of the comparison. The `--` separator makes it clear that `src/` is a path, not a revision.

For a quick look at a single file with no prompts, `git difftool -y -t <tool> HEAD -- notes.md` would open that file against its committed version and move on without asking.

## Making one tool the default

Setting `diff.tool` in the global configuration means `-t` is rarely needed. The launch string lives under `difftool.<name>.cmd`, where `$LOCAL` and `$REMOTE` stand for the two files Git prepares. A `difftool.<name>.path` key can name an executable that is not on the search path. Keep the variables quoted so paths containing spaces survive the launch. The settings are read on every invocation, so edits take effect at the next run without restarting anything.

## Mistakes to avoid

Running the command without any configured tool leads to an error that is easy to misread as a problem with the repository. Set `diff.tool` once, or pass `-t` each time, and confirm the name with `--tool-help`.

Using `-y` on a large range opens a window for every changed file in quick succession. Combine it with `--dir-diff` where the tool supports directory views, or limit the paths first.

Do not assume the tool will write changes back into your working tree. Ordinary difftool use is read-only with respect to the repository; if you edit a file inside the tool, those edits are saved to the working copy only when the tool itself writes them, so check before committing.

Finally, a visual tool shows content, not intent. Pair the review with `git diff --stat` or `--name-status` first to see the shape of the change, then open the tool for the files that need a closer look.
