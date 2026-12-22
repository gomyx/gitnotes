# git diff-pairs: turning raw diff records back into a patch

`git diff-pairs` reads raw diff records from standard input and produces the corresponding diff output, which makes it the second half of a pipeline whose first half is a plumbing command that emits raw records.

## Why the command exists

Several plumbing commands, including `diff-tree`, `diff-index`, and `diff-files`, can print the same raw records that describe which paths changed and how. Often a script wants to select, sort, or filter those records before deciding what to display. `diff-pairs` closes that loop: it accepts the records you have already chosen and expands them into patches or summaries using the same diff machinery.

The input must be in the NUL-terminated form, which is why the `-z` option is effectively required on both sides of the pipe. Records without that framing can be ambiguous when filenames contain unusual characters, and the command is designed around the unambiguous variant.

## Input and output

Each input record carries the old and new mode, the old and new object names, a status letter, and the path or paths involved. Renames and copies carry two paths, which is why the format is NUL-separated rather than line-based. The command reads records until end of input and writes its results in the order it received them.

Because the command is a diff consumer, most diff output options apply to it. `-p` requests a unified patch for each record. `--raw` reproduces the record format, which is useful when you want to confirm that a filter kept the entries you intended. `--name-only` and `--name-status` give a compact list of paths for each record.

Whether the command is available depends on your Git version. The feature arrived relatively recently, so check the installed version before building a script that depends on it.

## Worked example

```
$ git diff-tree -r -z --raw HEAD~1 HEAD \
    | grep -z '^:.* M' \
    | git diff-pairs -z -p
```

The first stage lists every path changed between the previous commit and the current one, recursing into subdirectories. The `grep` stage keeps only entries whose status is `M`, meaning modified, and discards additions and deletions. The final stage turns the surviving records back into a patch. The pattern assumes the status letter sits immediately before the tab that precedes the path; adjust it if your filter needs to match differently.

The point of the example is the shape of the pipeline, not the grep expression. Any selection logic that operates on NUL-separated raw records can sit between the two commands.

## Mistakes to avoid

The most common problem is feeding the command text that is not in raw form. If you pipe the human-readable output of a porcelain command into it, the parser will not find the records it expects and the result will be empty or an error. Always generate the input with a plumbing command set to raw mode.

Dropping `-z` on one side of the pipe and keeping it on the other causes silent misalignment, because one stage will read newline-terminated records while the other writes NUL-terminated ones. Keep the option consistent across the whole pipeline.

Do not assume the command will reorder or deduplicate records for you. It processes input as supplied, so a duplicated line produces duplicated output.

Finally, treat the command as a building block for scripts and tooling rather than something to type interactively. For one-off inspection of a range of commits, `git diff` or `git log -p` remains simpler and easier to read.
