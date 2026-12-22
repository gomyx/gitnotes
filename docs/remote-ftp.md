# git remote-ftp: reading ftp:// remotes through the shared transfer code
Git's remote-ftp entry point serves ftp:// URLs, but it is not a separate client: it is the same program that handles HTTP remotes, selected because the URL scheme is ftp.
Most people meet this helper only when a legacy mirror still publishes a repository over FTP. The sections below explain what the binary is, how it behaves, which settings still apply, and how to check that a build supports the scheme at all.

## What the binary is
Git's build installs git-remote-ftp as a link to git-remote-curl. The same executable backs git-remote-http, git-remote-https and git-remote-ftps. Git hands it the remote name and the URL, and the URL scheme determines the protocol path inside the program.

Because the code is shared, a bug fixed for one scheme usually reaches the others in the next release, and the transfer settings described below behave the same way for each.

## Protocol behavior
FTP has no server-side Git program, so the transfer uses the dumb protocol. The client reads the list of refs from a plain file, then downloads the object packs it needs. Nothing is negotiated on the server, which means fetches are slower on large histories and offer none of the smart protocol's shortcuts.

Pushing is not something to plan around over FTP. If a workflow depends on writes, move the repository to a smart-capable host. Treat the ftp scheme as a read path for archival or legacy mirrors.

## Settings that still apply
The helper reads transport settings from the http namespace even though the scheme is ftp. The ones most often needed are:

- http.proxy, when the FTP server is reached through an outbound proxy
- http.sslVerify, which matters only for ftps, but is read here too
- http.extraHeader, for proxies that require a header on every request

Verbose transfer logging is controlled by the GIT_TRACE_CURL environment variable. Setting it to a file path, as in the example below, writes the full conversation to that file.

## Worked example
This lists the refs of a mirror and records the transfer trace for later inspection. The host name is a placeholder.

```sh
GIT_TRACE_CURL=$HOME/ftp-trace.log git ls-remote ftp://mirror.example.net/pub/project.git
```

Then clone with a depth limit, `git clone --depth 1 ftp://mirror.example.net/pub/project.git project-shallow`, to keep the download small while testing.
The first command shows whether the server answers and which refs it publishes. The second confirms the objects arrive intact before a full copy is made.

## Listing before cloning
A directory listing alone does not prove that a mirror is complete. When the repository matters, compare the advertised refs from the mirror with a second source, since FTP servers sometimes lag behind the primary. A ref that appears on one side and not the other is the signal to pause before cloning.

## Mistakes to avoid
- Putting a password in the URL. The URL is echoed in error messages and in shell history, so use a credential helper or a netrc style file instead.
- Assuming FTP protects data in transit. Plain FTP sends credentials and content unencrypted.
- Expecting a push to work because the clone did. The clone uses reads that the dumb protocol supports; writes need a different path.
- Ignoring a redirect or a changed host name after a server migration. Update the remote URL rather than hoping the old one keeps resolving.

To confirm that a build understands ftp at all, run `git version --build-options`. It lists the transfer library the binary was compiled against. If the transfer library line is missing, the build was made without network transport support and no ftp remote will work with it.
