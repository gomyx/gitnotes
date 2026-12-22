# git stripspace

stripspace reads text on standard input and writes a tidied copy to standard output, removing trailing whitespace and redundant blank lines, which is the same cleanup git applies to commit messages.

## What the default cleanup does

Three things happen to each line. Trailing spaces and tabs are removed from the end of every line. Runs of consecutive empty lines are reduced to a single empty line. Empty lines at the very start and very end of the input are dropped. Interior whitespace and the content of each non-blank line are left alone, so indentation inside a code sample survives.

Because the tool does not interpret the text, it is safe on any plain input: a commit message, a generated changelog fragment, or a configuration file that tolerates blank lines.

## Comment-aware modes

-s (--strip-comments) removes every line that begins with the comment character, which is # unless core.commentChar says otherwise. This is the step that deletes the instruction block git writes into an editor when you compose a commit message. -c (--comment-lines) does the reverse: each line is prefixed with the comment character and a space, which is how the text of a diff or a status listing is quoted into a message template.

The two modes are exclusive. Stripping comments and then commenting the result is a legitimate way to reformat notes, but run each step separately so the intermediate output can be checked.

## Where git itself does the same

The commit command applies a similar cleanup when it reads a message, and its --cleanup option selects among modes such as strip, whitespace, and verbatim. stripspace gives you the same transformations outside a commit, which is useful for checking a message before committing or for normalizing text in a release-note script.

Running stripspace twice produces the same output as running it once, so it is safe in a pipeline even when the input is already tidy.

## Diffing the cleanup

Clean a hand-written message and check that its body is unchanged apart from whitespace:

```sh
git stripspace < draft-message.txt > clean-message.txt
diff -w draft-message.txt clean-message.txt
```

The -w flag tells diff to ignore whitespace differences, so the output shows only the blank-line and trailing-space changes that stripspace made.

## What it will not touch

stripspace is not a general formatter. It does not rewrap paragraphs, sort lists, or convert line endings, so a file with CRLF endings may keep its carriage returns after the pass. Convert those first if they matter.

Stripping comments removes lines that merely start with the comment character, including a shell comment inside a pasted snippet. Review the result before using -s on a message that contains such content.

## Choosing between modes

Use the default mode for prose, and -s for a commit message template that still carries comment lines. Use -c when you want to quote text into such a template. Running the default pass before -c avoids quoting stray blank lines, which would otherwise appear as bare comment markers in the template.

## Trailing whitespace specifically

Tabs at the end of a line are removed the same way spaces are, so a line of code that ends in an alignment tab loses it. Spaces inside a line survive untouched, including the double space some writers leave after a sentence and the padding used to align columns in a plain-text table.
