# git cvsserver: serving Git repositories to CVS clients

Git cvsserver is a small program that speaks enough of the CVS protocol for existing CVS clients to check out and commit to Git repositories, which lets a team migrate its tooling gradually rather than all at once.

## What it is and is not

The server translates CVS requests into operations on a Git repository, so the repository remains a normal Git repository that other Git users can clone and push to. It is a compatibility layer rather than a full CVS server, and it covers the common operations such as checkout, update, and commit. Features that CVS offers but Git does not model, such as some tag and branch semantics, are simplified or unavailable. Treat it as a bridge for a transition, not as a long-term home for a project.

## Enabling access in configuration

Access is off by default. The `gitcvs.enabled` setting in the repository configuration turns it on for that repository, and leaving it unset keeps the repository hidden from CVS clients. Settings for the server live under the gitcvs section, and they should be reviewed before exposure, because they control which encoding conversions are attempted and how the state database is named.

```sh
git config gitcvs.enabled 1
git cvsserver server --base-path /srv/git /srv/git/project.git
```

## Running the server

The program is invoked with a mode argument. The server mode is used when a client connects through a secure shell tunnel, in which case the program reads from standard input and writes to standard output. The pserver mode is used when the program listens for direct connections, and that mode relies on the CVS password conventions of the original protocol. The base path option sets the directory under which repositories are resolved, so clients can name a module without seeing the full filesystem path.

## Database and state

The server keeps its working state in an SQLite database that it creates inside the repository. That database holds a mapping from CVS revision numbers to Git commits, and it is rebuilt from the Git history when it is missing or out of date. Deleting it forces a rebuild, which can take a while on a long history, but it does not change the Git data itself. The server needs the Perl database interface modules installed, and the program will fail with a clear message if they are missing.

## Security notes

The CVS protocol has weak authentication and sends some data in forms that are easy to read on a shared network. Running the program behind a secure shell tunnel or a private network avoids exposing it directly. Give each account only the access it needs, and remember that a commit made through the server is attributed to the identity the client supplies, which must be checked against the repository's expectations. Logs from the server can reveal module names and file paths, so restrict their readers as well.

## Migration advice

Run the server alongside Git for a short period while you test the CVS tooling against a copy of the repository. Compare checkouts from both sides after a few commits to confirm that the content matches. When the old clients are retired, disable the setting and remove the database so that the repository carries no leftover state.

A request for a repository that the configuration has not enabled receives an error from the server, not an empty checkout, which makes a misconfigured module easy to spot. After enabling a new repository, run a checkout from a client on another machine to confirm that the module name resolves and that the base path is correct.
