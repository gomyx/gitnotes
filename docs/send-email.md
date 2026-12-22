# git send-email: mailing patch series through an SMTP server
git send-email reads formatted patch files and delivers them one message at a time through an SMTP server, so a series reaches a mailing list intact without a mail client rewriting whitespace or line wrapping.
It is the usual last step for projects that review changes by email. The sections below cover the pipeline that feeds it, how recipients are set, the checks that prevent accidental mail, threading for revised series, and a worked example.

## The usual pipeline
Patch files come from git format-patch, which writes one file per commit with the commit message and diff in a mail-ready layout. send-email takes those files as arguments and sends them in order. Keeping the two steps separate lets you read and edit the patches before anything leaves the machine.

## Recipients
--to and --cc name the addresses for every message in the batch. The same values can be stored in the configuration as sendemail.to and sendemail.cc, which saves retyping them for a project you send to often. Per-message headers inside a patch file can also name recipients, and the command reads them unless told not to.

The SMTP server itself is set with the sendemail.smtpServer key. Its port, encryption and user name follow the same pattern under the sendemail namespace. Check `git help send-email` for the exact key names on your version before scripting them.

## Safety checks
--dry-run prints each message that would be sent, with its headers, and sends nothing. It is the right first run for any new series. --confirm controls when the command pauses for approval before it sends; the default is to ask once per batch in an interactive terminal, and automation should set the value explicitly.

Read the recipient list in the dry run. A mistyped list name or a copied address from an old thread is the most common cause of a series landing in the wrong place.

## Threading revised series
A revised series should reply to the first message of the previous version so readers see one thread. --in-reply-to with the message identifier of that first message does this. The cover letter, when present, is sent first and the patches follow in order, which keeps the thread readable.

## Worked example
Format the last three commits with a cover letter into a directory, dry run the send, then send for real:

```sh
git format-patch -3 --cover-letter -o outgoing/
git send-email --dry-run --to=dev-list@example.org outgoing/*.patch
git send-email --to=dev-list@example.org outgoing/*.patch
```

The first command writes four files: a cover letter and three patches. The dry run prints the messages without contacting the server. The final command sends them, after the confirmation step described above.

## Mistakes to avoid
- Sending before the SMTP settings are in place. The command fails on the first message and may leave the series partly delivered, so check the server key first.
- Passing patches in a shell glob that sorts them out of order. Their names carry the sequence number, so a plain sort on the names keeps the series correct.
- Forgetting --in-reply-to on a revision, which starts a new thread that reviewers have to connect by hand.
- Editing a patch file after the dry run and sending the old version. Rerun the dry run after any change.
- Leaving old recipients in the configuration when a project changes its list. Those keys persist until removed.

When a message is rejected by the server, the error names the failing address. Fix the one address and resend only the remaining files, not the whole series, so reviewers do not receive duplicates.
