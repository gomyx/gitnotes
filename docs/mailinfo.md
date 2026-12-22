# git mailinfo

mailinfo separates a single email message into its commit metadata, its log text, and its patch, writing the body and the patch into two files you name.

## Inputs and outputs

The usage line reads git mailinfo followed by two file names and then a redirection from the mail itself. The first file receives the commit message body, and the second receives the diff. Summary lines naming the author, the author's address, the subject, and the date are printed to standard output, so a script can capture them with a simple redirect. The command does not create a commit and does not alter the repository, which makes it a safe thing to run while inspecting a message.

## Options that change the subject

The subject line of a patch email often carries bracketed tags such as a version marker or a series number. By default those brackets are stripped. The -b flag keeps the non-patch brackets that were removed, and -k keeps the subject intact, which is useful when the subject is meaningful as written. The -m option copies the Message-ID header into the end of the commit message, which lets you trace the commit back to the thread it came from.

## Character encoding

Mail is often encoded in a charset other than the one your repository expects. The -u option re-encodes the metadata into the configured commit encoding, while -n disables that conversion and leaves the original bytes alone. The --encoding option names a specific target charset for the re-encoding. Pick the choice deliberately, because a mismatched encoding turns names and subjects into unreadable text without raising any error.

## Example

Splitting a single patch email into its message and diff takes two file names and a redirection:

```
git mailinfo msg.txt patch.diff < 0001-fix-parser.patch
```

After the run, msg.txt contains the commit body and patch.diff contains the changes. The standard output reports the author, subject, and date, which you can compare against the original email before committing anything.

## The scissors line and quoted carriage returns

Many senders place a line of dashes and scissors below the part they want kept. The --scissors option tells the command to discard everything above that marker, and --no-scissors turns the rule off. Use the default unless you know the sender's convention. The --quoted-cr option decides what happens when a carriage return appears inside the message, and the accepted actions are named in the usage text.

## Where the summary goes

The lines printed to standard output are meant for people and simple scripts. They are not a formal interface, so a script that depends on exact wording should read the two files the command writes and derive what it needs from them. Keeping the summary separate from the content also means the redirection that feeds the message in does not mix with the output you read.

## Pitfalls

It is easy to forget that mailinfo only extracts. Running it does not apply the patch, and the diff file sits in the working directory until you act on it. The normal path for a series of patch emails is git am, which combines extraction with the commit step. Reach for mailinfo when you want to inspect or transform a message before deciding what to do with it.

Redirection order also matters. The input must come from standard input through the less-than sign, and the two output names must come before it. Supplying the mail as a file name instead of through redirection changes how the command reads its arguments.

Finally, do not assume the subject in the summary is the subject the commit will carry. Options such as -k and -b change what is kept, so the printed line reflects the settings you passed in that run.
