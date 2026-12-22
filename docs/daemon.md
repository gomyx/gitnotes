# git daemon: serving repositories over the git protocol

The git daemon program listens on a TCP port and hands out repositories through the git:// protocol, which has no encryption and no authentication, so it suits read-only distribution on networks you trust.

## Exporting a repository

By default the daemon serves only repositories that carry a marker file named git-daemon-export-ok inside the git directory. That opt-in marker prevents accidental publication of private projects when a parent directory is shared. Creating the file with an empty content is enough. The `--export-all` option removes the requirement and serves every repository under the base path, which is convenient on a closed network and dangerous anywhere else.

## Starting the server

The base path option tells the daemon where repository names are resolved from, so a client that asks for project.git is looked up under that directory. The default port is 9418, and the `--port` option changes it when that number is unavailable. The `--listen` option restricts the address the daemon binds to, which is the first control to use when the machine has more than one network interface. The verbose and reuse-address options help during testing, the second one letting a restarted daemon bind again without waiting for the old socket to clear.

```sh
git daemon --base-path=/srv/git --export-all --reuseaddr --verbose
git clone git://localhost/project.git
```

## Enabling writes

The daemon is read-only by default. The receive-pack service, which accepts pushes, must be enabled explicitly with the `--enable` option, and it should only be enabled on a network where every client is trusted, since anyone who can reach the port can then write to the repository. Read access is governed by the upload-pack service, which is on by default. Turning services on or off is done per service name, and the set of names is listed in the program's help output.

## Network exposure

The git protocol travels in clear text, so anyone on the path can read the repository contents, and nothing stops a client from claiming to be someone else. Firewalls should allow the port only from the addresses that need it, and the daemon should never be published on the open internet without an additional layer such as a secure tunnel. The per-connection limits and timeouts are worth setting when the daemon is reachable by many clients, because a stalled connection otherwise holds a slot open.

## Checking that it works

After starting the daemon, run a clone from another terminal or another machine. A successful clone confirms that the export marker or the export-all option is in effect, and a message about the repository not being exported points to a missing marker. The verbose log shows each request as it arrives, which is the quickest way to see whether a client is reaching the daemon at all. If the connection is refused, the problem is in the listen address or the port, not in the repository.

## Running it as a service

Long-running deployments usually start the daemon from a service manager rather than a shell, and the daemon can be run in the foreground under such a manager without any special flags. Give the service account read access to the repositories and nothing more. Restart the daemon after changing its options, because it reads them only at startup, and keep a note of the base path so that the next person can find the repositories without guessing.
