# git column: arranging plain lists into aligned columns

Git column reads newline-separated items from standard input and prints them in aligned columns, and it is the same formatting code that other porcelain commands use when they are asked for column output.

## Where the input comes from

The command has no arguments of its own that name files. It expects one item per line on standard input, so it is almost always used at the end of a pipeline. Typical sources are a git subcommand that lists names, a text file you have prepared, or the output of a search. Because it is a filter, it does not read the repository, which means you can use it on any text, including output that has nothing to do with git.

## Layout modes

The `--mode` option controls two things at once. The first part is whether colour or column formatting is applied at all, and the accepted values are `always`, `never`, and `auto`. The second part is the layout, given after a comma, with values `column`, `row`, `plain`, and `dense`. The `column` layout fills down each column before moving right, which reads well for alphabetical lists, while `row` fills across. The `plain` layout disables columns and prints one item per line, and it is handy when a downstream script expects that shape. The `dense` layout packs items more tightly when lengths vary.

When you use `auto`, the output is only formatted if standard output is a terminal. That is why a script that writes into a file gets plain lines unless you say otherwise, and why the `always` value is needed when you want the columns in a captured file.

## Width, padding, and indentation

The `--width` option sets the total line width in characters. When it is not given, git tries to measure the terminal, so the value is only needed for captured output or for a fixed layout in documents. The `--padding` option sets the number of spaces between columns, and `--indent` adds a string in front of every line. The `--nl` option replaces the newline that ends each row, which can be useful when the output must be pasted into a single-line prompt.

```sh
git branch --format='%(refname:short)' | git column --mode=column,dense --padding=3
```

## Setting defaults in configuration

Several porcelain commands consult the `column.ui` setting and a per-command setting such as `column.branch` or `column.tag`. Setting `column.ui` to `auto` makes every supporting command use columns when printing to a terminal, while leaving it unset keeps the familiar one-per-line output. Per-command settings override the general one, so you can keep branch listings in columns and tag listings as plain lines, for example. These settings affect only commands that support them, and they do not change how git column itself reads its input.

## Common surprises

The most frequent complaint is that colours appear in the output or that the columns break when the input contains escape sequences. Column width is calculated from the raw text, so colour codes make items look wider than they are and shift the layout. Strip colour first with a format string or with `--no-color` on the source command. A second surprise is that empty lines are skipped, so you cannot use the command to print blank separators. Finally, very long items wrap onto the next row rather than truncating, which can look messy in narrow terminals but never loses text.

Because the column layout reads down each column first, the order of the input determines the reading order on screen. Sorting the list before piping it into the command is the usual step when alphabetical output matters, since the command itself never reorders items.
