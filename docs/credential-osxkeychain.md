# git credential-osxkeychain: keeping logins in the platform secret store

The osxkeychain helper saves Git credentials in the secret store that the operating system provides, so a password is entered once and reused without ever being written to an ordinary file.

## What it stores and where

When the helper stores a credential, the value goes into the system secret store under an entry keyed by the protocol, host, and username. Git does not see the stored value again until a request arrives that matches the entry. Because the store belongs to the operating system, other applications running under the same account may be able to read or manage the entry, so it is not an isolated vault for Git alone. The helper itself does not keep a separate copy of the password anywhere else.

## Enabling it

The helper is configured by name in the credential helper setting. Setting it globally makes every repository on the account use it, and it is the usual choice on a personal machine. The helper is only available in builds that include it, which is the case for the packages distributed for that platform. On other systems the same command fails with a message that the helper is missing, and the chain then falls through to the next entry if one exists.

```sh
git config --global credential.helper osxkeychain
git credential-osxkeychain erase <<'EOF'
protocol=https
host=git.example.org

EOF
```

## The get, store, and erase actions

The helper understands three actions. The get action looks up a credential that matches the request and prints it, which is what runs when a network command needs a password. The store action writes the credential that a successful request produced, and it is triggered by the approve step. The erase action removes an entry, and it is triggered by the reject step after a failed login. The example above calls erase directly, which is handy when you want to force a prompt without waiting for a failure. Remember the blank line at the end of the input, because the helper reads until it sees one.

## Clearing or replacing an entry

After a password change, the stored value is stale, and every network command will fail until the entry is replaced. The simplest fix is to run the erase action for that host and then perform any operation that needs authentication. Git will prompt, and the new password will be stored. Remember that the username in the request has to match the stored one, since a different username creates a separate entry rather than replacing the old one.

## Limits to keep in mind

The helper depends on the operating system store being available, so it does not work for an unattended job that runs without an interactive session to unlock the store. It also stores credentials per machine, so they do not follow you to another computer. Some secret stores prompt for access the first time a program uses an entry, and that prompt can appear at an odd moment in a long-running command. Accept it only when you recognise the program asking.

## Relation to other helpers

When the osxkeychain helper and a plain-text store are both listed, git tries them in order, so the placement of each entry in the configuration decides which one answers first. Placing the secret store first is the usual choice, since it keeps the password out of the file system. Removing a stale helper from the list is done by setting the value again to an empty string and then adding the desired helpers back in order.
