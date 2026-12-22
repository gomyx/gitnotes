# git imap-send

git imap-send reads a mailbox from standard input and appends its messages to a folder on an IMAP server, so a patch series can land in a mail client for review.

## Where the messages come from

The command expects mbox-formatted input, which is the same layout that format-patch produces when told to write to standard output. Each message in the stream becomes one appended message on the server. Because the input is ordinary mail, the server and the mail client treat the result like any other message, including threading by subject and the presence of attachments or inline text.

## Configuration

Connection details come from the configuration system under the imap section. The keys that matter most are imap.host, which names the server, imap.port, imap.user, and imap.folder, which sets the default destination. The imap.sslverify setting controls whether the certificate is checked, and imap.tunnel can route the connection through a helper program. Passwords can be stored under imap.pass, but that places a secret in plain text inside the configuration file, so consider keeping the file private if you do this.

Several options act on the same settings. The -f flag overrides the folder for one run, --list prints every folder the server reports, and --curl selects the libcurl-based transport. The -v and -q flags adjust how much the command reports while it works.

## Example

The next pipeline sends the last commit of a branch as a message into a drafts folder:

```
git format-patch --stdout -1 HEAD | git imap-send -f Drafts
```

Output from format-patch is written to standard output and piped in, so nothing is saved to disk. The folder name must match one the server actually has. If it does not, the command reports the failure and the messages are not appended.

## Listing before sending

Before sending anything, confirm the server layout with the list option. The output names each folder, including nested ones, using the separator the server reports. Reusing that exact spelling with -f avoids the common problem of a folder being created in the wrong place or not at all.

## Message content

The messages are appended as they were produced, so their headers, including the subject and any Message-ID, travel unchanged. A series sent this way can be threaded and searched in the mail client just like one received from a list. The command takes whatever mbox it receives, so choosing a sensible set of messages before piping them in is the caller's job.

## Relation to send-email

Delivering patches to recipients is a separate job, handled by git send-email, which speaks SMTP. imap-send does not deliver mail to anyone. It only places copies in a folder on an IMAP account, which suits a personal record or a drafts pile rather than distribution.

## Mistakes

A frequent surprise is that the command appends rather than replaces. Running it twice with the same input stores the messages twice. Keep track of what has been sent, or send to a scratch folder while testing.

Another is assuming the input is a single patch. The command accepts any mbox, so a stray file or an empty stream may append nothing and report success in a confusing way. Check the message count in the destination folder after the first run.

Finally, disabling certificate verification to get a connection working hides a real problem and exposes the password to an impostor. Fix the trust store or the host name instead of turning checking off.
