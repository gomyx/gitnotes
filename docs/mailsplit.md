# git mailsplit

mailsplit cuts an mbox file or a Maildir into numbered single-message files, one per message, placed in a directory you name.

## Input forms

The command accepts either an mbox file, where messages are concatenated and separated by lines beginning with From, or a Maildir, which stores each message as its own file. Several inputs can be listed in one run, and the messages are numbered consecutively across all of them. The output is written in order, so the first message in the first input becomes the first numbered file. Nothing about the messages themselves is changed, only their separation.

## Output naming

Output files are named with zero-padded numbers. The -d option sets the width of that number, and -f sets the starting value, which is useful when you are adding a second batch to a directory that already holds earlier files. The directory is given by -o, and the usage text shows the directory attached directly to the flag without a space, so write -oout rather than -o out. When the command finishes, it reports how many messages it wrote, which lets a script check the count against what it expected.

## Example

Splitting a series saved in one file into a directory called split, then listing the result, looks like this:

```
mkdir -p split && git mailsplit -osplit series.mbox
```

The output files are then available as ordinary text for further processing, such as feeding each one to git mailinfo or inspecting it by eye. Creating the directory first with mkdir -p ensures the destination exists, which avoids an error on the first attempt.

## Carriage returns

Some mail was written with Windows-style line endings, where each line ends in a carriage return followed by a newline. By default the command strips the carriage return as it splits, which yields clean text for later tools. The --keep-cr option preserves those returns exactly as they appeared in the source. Keep them only when a later step needs the original bytes, since most patch tools expect plain newlines.

## Relation to other commands

mailsplit is the first step of the older patch pipeline. It separates messages, and a further step examines each one. Modern workflows usually skip the separate split by applying a series directly with git am, which performs the splitting internally. The explicit form is still useful when you want to see or edit individual messages before they reach the repository.

Because each output file is a complete message, you can reorder or drop files before processing. Renaming a file to change its place in the sequence works the same way as the numeric prefix, as long as the later step sorts by name.

## Pitfalls

Pointing the command at a file that is not an mbox produces either no output or a single file containing unexpected content. Check the first line of the input with head before splitting. A file that begins with a line starting with From but lacks the usual header structure can be split incorrectly.

Reusing a directory without thought is another trap. Files written by an earlier run remain in place, and a new run with the default starting number overwrites any matching names. Use -f to start past the existing numbers, or choose a fresh directory for each batch.

Finally, the separator rule is strict in the mbox case. Lines inside a message body that begin with From and a space can be mistaken for boundaries if the mail was not escaped when it was written. The split then looks too long in count, and the message pieces will not match the original sequence. Compare the count against what the sender promised before continuing.
