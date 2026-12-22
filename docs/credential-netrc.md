# git credential-netrc: reading logins from a netrc-format file

Git credential-netrc is a contributed credential helper that reads usernames and passwords from a file in netrc format, so that entries already used by other tools can serve Git without a second password store.

## Where it comes from

The helper is not built as part of the core program. Its source lives in the contrib area of the git source tree, and it is a script rather than a compiled binary. That means it has to be copied onto your command path before git can find it, and it inherits whatever runtime the script requires. Because it is a contributed tool, it follows its own release rhythm, and a version shipped with one system may behave differently from the source you build yourself.

## Building and installing

From a source checkout, the contrib directory includes a small makefile for the helper. Running make in that directory produces the script, and copying the result to a directory on your path makes it available under the name git-credential-netrc. Git then recognises it when a credential helper is configured with the short name netrc. Check the installation with a version or help flag before depending on it in a configuration file, so that a missing script is found early rather than at the first network prompt.

## Pointing the helper at a file

By default the helper reads the standard netrc file in your home directory. The `-f` option names a different file, which is the usual approach when you want work credentials kept apart from personal ones. The helper can then be placed in the credential chain with an argument string that carries the option, so the setting travels with your global configuration rather than with any one repository.

```sh
git config --global credential.helper 'netrc -f ~/.netrc-work'
```

## Entry format and matching

The file uses the familiar netrc layout, where a machine line names the host and login and password lines follow. Entries are matched against the host of the request, and the helper returns the login and password for the first match it finds. Because the matching is by host, two entries for the same host in one file cannot be told apart, so keep one entry per host and per identity. Adding a port to the host or using a different subdomain changes the match, which is a frequent cause of a helper that appears to ignore an entry.

## Permissions and exposure

A netrc file stores its passwords in plain text, so the file should be readable only by its owner. Restrict it to owner-only access and keep it out of version control. Backups that copy the home directory will copy the file as well, so consider where those backups go. The helper does not encrypt anything, and it does not protect against another process that runs as the same user.

## Limits of the approach

The helper reads credentials but does not write new ones, so approving a new password means editing the file yourself. Changing a password on the server requires updating the entry manually, and the stale value will keep failing until you do. The helper also depends on the matching rules described above, so a request that uses a path-scoped credential may not find an entry written for the host alone. When any of those limits matter, a credential store with a write action is a better fit.

Because the file is read on each request, editing it takes effect on the next network command without restarting anything. Keep a backup copy before editing, and check that the file permissions are still owner-only afterwards, since some editors write a new file with looser defaults.
