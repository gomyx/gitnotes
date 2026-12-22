# git credential-cache: holding passwords in memory for a limited time

The credential-cache helper keeps usernames and passwords in a memory-only process for a limited time, so that repeated network operations against the same host do not prompt you again.

## How the cache is held

When the helper first stores a credential, it starts a small background process and passes it the credential over a Unix domain socket. The process keeps the secret in memory and never writes it to disk, which is the main advantage over a plain-text file. Each stored entry expires after its timeout, and the background process ends when nothing is left to hold. Because the credentials exist only in memory, a reboot clears them, and so does logging out of the session that started the daemon in some setups.

## Setting the timeout

The default lifetime is 900 seconds, which is fifteen minutes. The `--timeout` option changes it, and the value is given in seconds. A longer timeout saves prompts during a working day but widens the window in which a password is available to anyone who can reach the socket. The option is passed through the credential helper setting, so it applies to every repository that inherits that configuration.

```sh
git config --global credential.helper 'cache --timeout=3600'
```

## Choosing the socket

The `--socket` option sets the path of the Unix domain socket. When it is not given, git uses a directory in the home folder, which keeps the socket private to the user. Choose a different path only if you have a reason to share it between accounts, and in that case make sure the directory permissions prevent other users from connecting. A socket left behind by a crashed daemon can block a new one from starting, and removing the stale socket file resolves that.

## Clearing stored entries

The helper has an exit action that stops the background process and discards everything it holds. Running it is the quickest way to force a fresh prompt, for example after a password change on the server. Since the action operates on the socket, it must be run with the same socket path if you chose a non-default one. Stopping the daemon does not change any credentials elsewhere, so the server still needs the new password.

## Where it fits among other helpers

The cache is a reasonable middle ground when you cannot use an operating system store and do not want a plain file. It does not persist across reboots, so it cannot replace a store for unattended jobs such as a scheduled backup. Scripts that run unattended should use a different helper or a token supplied through the environment. Setting several helpers in sequence is allowed, so you can place the cache after a store and let it serve only on a miss.

## Security notes

Anyone with the same account on the machine can usually reach the socket, so the cache does not protect against local users who share a login. It also keeps the secret in process memory, where a debugger attached by the same user could read it. The helper is best regarded as a convenience that limits exposure to a session rather than as a vault.

The cache helper has no settings beyond its timeout and socket path, so any stricter policy has to come from elsewhere. Limiting which repositories set the helper, or placing it only in an include file used by trusted projects, is a practical way to keep it away from machines and hosts where caching would be unwelcome. Because the process is a convenience rather than a control, it works best as one link in a longer chain whose earlier entries handle the sensitive cases.
