# git shell: a restricted login shell for accounts that only exchange Git data
git-shell is a login shell that allows only Git's transport programs and a small set of administrator-defined commands, so an account can push and fetch over a secure shell connection without receiving an interactive session.
It is set as the account's login program in place of a general shell. The sections below cover the commands it permits, how custom commands are added, setting it up on a server, and the failures people see when a client sends something else.

## Permitted commands
Out of the box, git-shell accepts three requests: the receive-pack program used for pushes, the upload-pack program used for fetches, and the upload-archive program used to produce archives. Any other command is refused, which is what makes the account safe to hand to people who should only move repository data.

The commands take a repository path as their argument. Paths are resolved relative to the account's home directory, so a client cannot reach into other parts of the filesystem through them.

## Custom commands
An administrator can add commands by creating a directory named git-shell-commands in the account's home directory and placing executable scripts there. A client may then run a script by name through the secure shell connection. Running help in an interactive session lists the custom commands and their descriptions when the scripts provide them.

Interactive logins are allowed by default when that directory exists. Creating a file named no-interactive-login in the same directory turns off the interactive prompt and leaves only the command path open.

## Setting it up
Locate the installed program, register it as an allowed login shell, then change the account's shell. The registration step matters because some systems refuse to log in an account whose shell is not listed in the shells file.

```sh
sudo sh -c "command -v git-shell >> /etc/shells"
sudo chsh -s "$(command -v git-shell)" gitdeploy
```

The first command appends the program's path to the list of permitted shells. The second changes the login shell of the account named gitdeploy. After that, a client connecting as that account can push and fetch using the usual remote URL, and an attempt to open an ordinary session ends immediately.

## Failure messages
A request for any program other than the permitted three is refused and the connection closes. A client that runs a command such as a directory listing sees a refusal rather than output. Clients that connect without a command and without the interactive directory set up will see a message stating that interactive logins are not allowed.

When a fetch or push fails with a message about an unknown command, check that the client is using the expected remote URL and that the repository path exists under the account's home directory.

## Mistakes to avoid
- Setting the login shell without adding it to the shells list, which can lock the account out of the server.
- Placing a custom script in the commands directory without making it executable, so it never runs.
- Assuming the restriction limits file access. It limits which programs the connection can start, while the repository itself is still readable and writable by the account's permissions.
- Granting the account other privileges such as membership in administrative groups, which undercuts the whole point of the restriction.
- Forgetting to keep the repository paths inside the home directory. A path outside it is refused, and the error looks like a missing repository.

After changing the shell, test with a single fetch from a separate machine and confirm that a plain session attempt is refused. Those two checks cover the main behaviors an administrator relies on.
