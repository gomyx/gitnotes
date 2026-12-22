# git remote-https: TLS-protected HTTP remotes with verified certificates
Git reaches https:// remotes through the remote-https helper, which runs the same smart-or-dumb logic as plain HTTP but verifies the server's certificate and accepts TLS and client-certificate settings.
Almost every hosted repository a developer clones over HTTP goes through this path. The sections below cover certificate verification, client certificates and private authorities, how credentials are obtained, and one example that scopes a setting to a single server.

## Certificate verification
By default the helper checks that the server certificate chains to a trusted authority and that its name matches the host in the URL. Both checks should stay on. When a check fails, the command stops before any repository data moves, so a failure is a sign to fix the trust setup rather than to disable the check.

The most common legitimate reason for a failure is a private certificate authority, such as one used inside a company network. The fix is to supply that authority's certificate, not to turn verification off.

## Client certificates and private authorities
Three keys cover the TLS identity side:

- http.sslCAInfo names a PEM file of authorities to trust in place of the system store
- http.sslCert and http.sslKey point to the client certificate and its private key
- http.sslCertPasswordProtected tells the client to prompt for the key's passphrase

Keep the key file readable only by its owner. A key that other users can read defeats the purpose of client authentication on a shared machine.

## Credentials
The helper does not store user names or passwords itself. When the server asks for credentials, Git consults the configured credential helper. The credential helper configured as credential.helper can be a cache, a platform keychain wrapper, or a plain store. Inspect what Git would send with `git credential fill`, which reads a description on standard input and prints the stored values, without contacting the server.

## Worked example
Trust a private authority for one host only, then check that the remote answers:

```sh
git config --global http.https://git.example.com/.sslCAInfo "$HOME/certs/internal-ca.pem"
git ls-remote https://git.example.com/platform/tools.git
```

The URL-qualified key applies only to requests whose address starts with that prefix. Every other HTTPS remote still uses the default trust store, which keeps the exception narrow.

## Mistakes to avoid
- Setting http.sslVerify to false in the global configuration. That silences warnings for every HTTPS remote on the machine, including ones on the open internet.
- Supplying only the leaf certificate for a private authority when the server sends an intermediate. Include the full chain in the PEM file.
- Putting a password directly in the URL. It is recorded in shell history and in reflogs of some tools.
- Using a key file with permissions wider than necessary, then wondering why an access check fails on a shared host.
- Assuming a certificate error after a host move is a client problem. Compare the presented certificate's name with the URL first, since the old certificate may simply not cover the new name.

For a failing handshake, rerun the command with `GIT_TRACE_CURL=1` set. The trace names the certificate that was presented and the reason it was rejected, which narrows the problem to trust, name matching, or expiry in one pass.
