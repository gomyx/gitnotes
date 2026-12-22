# git stage

stage is a thin alias that runs git add, so it accepts the same pathspecs and options and stages changes into the index in exactly the same way.

## Why the alias exists

The name reads naturally to people who think of the index as a staging area. The git program ships a stage entry that forwards every argument to add, and its usage text is the usage text of add. Nothing about the behavior differs: the working tree is read, file contents are hashed into blob objects, and index entries are updated.

Because it is only a forwarder, behavior that belongs to add also belongs to stage. Pathspec magic, the --patch interface, and the handling of deleted and renamed files all work the same way, and any option add gains later is available through stage as well.

## Options that matter in practice

-p (--patch) walks through each hunk and asks whether to stage it, which is the everyday way to split one working copy into several focused commits. -n (--dry-run) reports what would be staged without touching the index, and -v (--verbose) lists each path as it is added.

-A (--all) stages additions, modifications, and removals across the whole tree, not only the directory you are standing in. -u (--update) limits the operation to paths the index already tracks, leaving new untracked files alone. -i (--interactive) opens the menu-driven selector.

## Relationship to the index

The index sits between your edits and the next commit. Staging copies content into it, so a commit records the staged content rather than the file as it looks at commit time. Running the command with no pathspec does nothing useful, because add needs a pathspec or one of the all or update modes before it acts.

## Typical rhythm

Stage one fix and then review the hunks that actually entered the index:

```sh
git stage src/auth/token.c
git diff --cached --stat
```

Before a broad staging step, preview it with `git stage --dry-run -A` so no unrelated file slips in.

## Things that surprise people

Staging records content at that moment. Editing the file again afterwards leaves the index holding the older version, so the next commit will not contain the later edit. Run git diff without --cached to see what remains unstaged.

Be careful with -A in a repository with generated output. Ignore rules are respected, but a missing ignore entry can pull large build artifacts into the index in one step, and undoing that cleanly is tedious.

Do not write new scripts around the alias. Documentation and examples nearly always name add, and a script that calls the familiar name is easier for the next reader to check.

## Reviewing before committing

Staging is most useful when you review what you are about to commit. git diff --cached shows the content the next commit will record, and its --stat form gives a count per file. If the staged set looks wrong, git restore --staged removes paths from the index without touching the working copy, which is the safe way to back out of a mistake.

## Pathspecs and quoting

The arguments accept the same pathspec forms as add, including glob patterns and directory names. Quoting a glob keeps the shell from expanding it early, so git gets the pattern and matches it against the index and working tree itself. This matters for patterns such as docs/**/*.md, where an unquoted shell pattern would expand only one level.

## Staging part of a file

Patch mode is the way to stage part of a file. Each hunk appears with its context, and your answers decide what enters the index. Skipped hunks stay in the working tree as unstaged changes, so the next commit holds only the selected hunks and the rest waits for its own commit.
