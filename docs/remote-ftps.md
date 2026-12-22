# git remote-ftps: encrypted FTP remotes and their certificate checks
The remote-ftps helper handles ftps:// remotes, which carry FTP control and data over TLS, and it reuses the same transfer code that serves the ftp and HTTP schemes.
Encryption here is only as strong as the certificate checks you leave switched on. The sections below cover how the scheme is dispatched, which TLS settings matter, what the build must include, and where people tend to go wrong.

## Scheme dispatch
When Git sees an ftps:// URL it starts the helper named for that scheme. In most installations that helper is a link to the common remote-curl program, so the code path for ftps differs from ftp mainly in the TLS setup. Fetch and clone behave the way they do for ftp: the dumb protocol reads refs and packs from plain files, and nothing runs on the server to negotiate.

Because of that, expect read operations. Pushes over ftps are not a dependable workflow, and a repository that needs them belongs on a host with the smart protocol.

## TLS settings
Certificate handling is read from the http namespace, as it is for HTTPS remotes. The keys most often needed are these:

- http.sslCAInfo, a PEM file containing the authority that signed the server's certificate
- http.sslCert and http.sslKey, when the server asks for a client certificate
- http.sslVerify, which should stay true in every normal setup

The sslCAInfo key is the right tool for an internal certificate authority. It lets verification succeed without weakening it for every other host.

## Build requirement
The binary must be compiled against a transfer library that was built with TLS support. A build without it will accept an ftps URL and then fail during the handshake with a message about an unsupported scheme or protocol. Check the build with `git version --build-options`, which reports the transfer library version and its features.

## Worked example
Scope the CA file to one host by using a URL-qualified key, then fetch a bare repository:

```sh
git config --global http.https://files.example.org/.sslCAInfo "$HOME/certs/internal-root.pem"
git ls-remote ftps://files.example.org/srv/repo.git
```

The URL-qualified form applies only to requests whose URL begins with that prefix. Other hosts keep the default trust store, which is the behavior you want when a single internal server uses a private authority.

## Reading a failed handshake
Handshake failures fall into three groups: the certificate is not trusted, the name does not match, or the certificate has expired. The trace tells them apart, and each has a different fix. Trust problems call for http.sslCAInfo, name problems call for the correct host in the URL, and expiry needs whoever runs the server. Turning verification off fixes none of them; it only hides the first group.

## Mistakes to avoid
- Setting http.sslVerify to false globally to make one server work. Every later HTTPS and FTPS request then skips verification too.
- Pointing sslCAInfo at a chain that omits the intermediate certificate. The handshake fails even though the root is correct.
- Embedding user names and passwords in the URL. They appear in logs and in error text.
- Assuming an ftps URL means the server certificate is checked by name. Confirm that the host name in the URL matches the certificate's subject, because a mismatch is rejected.
- Forgetting that an expired client certificate looks like a generic handshake failure. Check its validity dates first.

If a fetch fails before any refs print, raise the transfer trace with `GIT_TRACE_CURL=1`. The trace records the handshake, so a certificate complaint shows up with the name of the rejected certificate rather than a bare exit status.
