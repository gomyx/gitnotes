# git credential-store: a plain-text file of credentials

Git credential-store is a helper that saves usernames and passwords as readable lines in a file, which makes it the simplest option to set up and also the least protected of the built-in choices.

## File location

By default the helper uses a file named dot git-credentials in the home directory. If a file named credentials exists under the git directory of the XDG configuration location, the helper uses that file instead, so the choice depends on which file is present. The `--file` option names an explicit path and takes precedence over both defaults. Using an explicit path lets you keep work credentials apart from personal ones, which is a common reason to avoid the default.

```sh
git config --global credential.helper 'store --file ~/.config/git/work-credentials'
```

## Line format

Each stored credential occupies one line in the form of a scheme, then the username and password separated by a colon, then the host. Special characters in the username or password must be percent-encoded, otherwise the line cannot be parsed back correctly. A file can hold entries for many hosts, and the helper matches the host and protocol of each request against the lines in order. Editing the file by hand is possible, but a stray space or a missing scheme will silently prevent the entry from matching.

## Enabling and scoping

Setting the helper globally means every repository on the account uses the same file, which is convenient on a personal machine. Setting it in a single repository limits its effect to that project, and that choice can be useful when a project requires a separate identity. Because the file is consulted on every network operation, a very large file slows nothing noticeable, but a file with many stale entries makes it harder to see which credential is in use.

## Permissions and exposure

The file contains passwords in clear text, so it must be readable and writable only by its owner. The usual setting is owner-only read and write, and checking it is worth doing after the file is first created, since the umask of the creating process can leave it more open than intended. Keep the file out of version control and out of any synchronised folder that other people can read. A backup of the home directory will include it, so treat those backups with the same care.

## Removing an entry

The reject action of a credential helper erases the matching line, and that is the path git follows after a failed login. You can also edit the file and delete the line directly, which is the clearest approach when you know exactly which entry is stale. After a password change on the server, removing the old line and then running a network command prompts for the new password and writes a fresh entry.

## When to choose something else

The plain-text store has no protection beyond the file permissions, so it is a poor fit for shared machines or for any account whose password carries broad access. A helper that uses the operating system's secret store, or the in-memory cache, avoids leaving a readable file behind. Use the plain store when you have a clear reason, such as a headless server where no secret store is available, and make sure the permissions and backup policy match that choice.

Changing the file while a command is running has no effect on that command, which has already read its credential. Make edits between operations rather than during one, and when several entries exist for one host, remove the stale ones first so that the first match is the one you intend to keep.
