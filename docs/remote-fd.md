# git remote-fd: relaying Git protocol over inherited file descriptors
The git remote-fd helper is a transport relay that moves Git protocol bytes between two file descriptors a parent process has already opened, rather than dialing a host itself.
Git calls the helper whenever a remote URL uses the fd scheme, so you rarely run it by hand. This note covers how the URL is read, where the helper fits, a small example, and the errors that come up most often.

## How the URL is read
The helper accepts URLs in this form:

The accepted shape is `fd::<infd>[,<outfd>][/<anything>]`.

The number before the comma is the descriptor Git reads from. The number after the comma is the descriptor it writes to. When only one number is given, the same descriptor serves both directions. Everything after a slash is ignored; it exists so the URL can look like a path, which keeps tools that expect a path-shaped remote from failing.

Because the descriptors belong to the parent, the helper does not open sockets, read configuration for a host, or prompt for credentials. Whatever authentication happened has already happened in the process that handed over the descriptors.

## Where it fits
Typical callers are wrapper programs that already hold a connected socket or a pipe pair. A supervisor might accept a connection, check the caller, and then start Git with the descriptors inherited. In that setup the wrapper, not Git, decides who may talk to the repository.

The helper has no options of its own. Whether Git will use the fd transport at all is governed by the protocol allow policy, set per scheme with the protocol.<name>.allow key. Check `git help config` on your version for the accepted values before relying on a particular one.

## Worked example
The commands below assume the wrapper has opened descriptor 3 for reading and descriptor 4 for writing, both connected to a repository server that speaks the Git protocol. Whether the protocol allow policy admits the fd scheme is a separate question, covered above.

```sh
git ls-remote fd::3,4/project
```

If the same descriptor is used in both directions, the single-number form `git ls-remote fd::3/project` is enough.

Both forms print the advertised refs. If the output is empty or the command exits at once, the descriptors are probably closed or pointing at something that does not speak the protocol.

## Reading the descriptors
A descriptor is only useful if the far end speaks the protocol Git expects. The helper does not validate what arrives; it passes bytes through. A wrong peer shows up as a protocol error from Git, usually at the first advertisement. Keep the wrapper's logging on while developing, and record which descriptor numbers were assigned, because inherited numbers can shift when a wrapper opens files of its own.

## Mistakes to avoid
- Passing descriptor numbers that the wrapper closed before Git started. Git reports a read or write error that looks like a network problem, but nothing crossed a network.
- Assuming the helper encrypts or authenticates. It only relays bytes. Any confidentiality comes from the transport the wrapper set up.
- Forgetting that the helper must be found on the search path that Git uses for its helpers. Running `git --exec-path` shows the directory Git searches first.
- Leaving descriptors open after the operation finishes. A long-running wrapper should close them so that the remote side sees end of stream.
- Mixing up the order of the two numbers. The first is the input side from Git's point of view, which is the descriptor that carries data from the server to Git.

When a relay misbehaves, set `GIT_TRACE_PACKET=1` on the same command. It prints each protocol packet as it passes through, which shows quickly whether the advertisement arrived at all.
