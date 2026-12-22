# git credential: the plumbing behind credential helpers

Git credential is a low-level command that asks the configured helpers for a username and password, and it speaks a line-based key and value protocol over standard input and standard output.

## The request format

Each request is a set of lines of the form key equals value, followed by a blank line that marks the end of the input. The keys that matter most are protocol, host, path, username, and password. Git fills in what it knows and leaves out what it does not, so a request for an HTTPS remote usually names the protocol and host and nothing else. When the helper sets the path key, the credential can be scoped to one repository on a server rather than to the whole host, and that scoping depends on the credential.useHttpPath setting being enabled.

## The three actions

The fill action asks the helpers for a credential and prints the completed set on standard output. The approve action tells the helpers that a credential worked, so they can store it for later use. The reject action tells them that a credential failed, so they can erase it. Approve and reject are the steps that keep a stored password current, and a helper that never receives them will keep handing out a bad password until someone clears it by hand. Porcelain commands call these actions automatically, so you normally only meet them when you are debugging.

```sh
printf 'protocol=https\nhost=git.example.org\n\n' | git credential fill
```

## Ordering helpers in configuration

The credential.helper setting may appear several times, and git consults the helpers in the order given until one returns a username and password. An empty value resets the list, which is how a repository can drop a helper inherited from the global configuration. A helper that is not on the path is reported as missing but does not stop the others from being tried, so a stale entry can hide a configuration error for a long time.

## Testing a helper by hand

To check what a helper actually does, feed it the same request that git would send and read the reply. The output of fill shows whether a helper supplied a password, and it shows the username that will be used. Treat that output as sensitive, because it contains the secret in plain text, and never paste it into a bug report or a shared log. Running the test in a throwaway shell with history disabled keeps the password out of your shell history.

## Writing a helper of your own

A helper is an executable whose name begins with git-credential- and which receives the action as its only argument. It reads the request on standard input and, for get, writes the username and password on standard output. Implementations should ignore actions they do not support, so that a store-only helper does not fail on erase. Because a helper runs with your full privileges, install only helpers you trust and check the code of any that arrived from elsewhere.

## Practical notes

When a prompt keeps reappearing, the cause is usually that no helper accepted the approve action, or that the host in the request differs from the host in the stored entry, for example because of a port number or a different subdomain. Comparing the output of fill with the entry you expected reveals the mismatch quickly.

A helper must also treat an incomplete reply with care. If the password line is missing from the output of a get action, the correct response is to report nothing rather than to supply an empty secret, because an empty password silently fails at the server and hides the real cause.
