# git instaweb

git instaweb starts a temporary web server that presents the current repository through gitweb, so you can browse history in a browser without setting up a permanent site.

## What it depends on

The command is a launcher, not a web server of its own. It needs gitweb to be installed so that it has pages to show, and it needs a local HTTP server program to host them. Several servers are supported, and the -d option chooses one by name. When the choice is left unspecified, the command picks from whichever servers it can find. Apache-style servers also need the path to their modules, which the -m option supplies. The usage text marks that option as relevant only for apache2, so other servers ignore it, and there is no reason to pass it when you are using a different server.

## Options

The -p flag sets the port the server listens on. The -l flag restricts binding to the loopback address, so only programs on the same machine can connect. Without it, the server may accept connections from other hosts on the network, which is usually unwanted for a casual browse. The -b flag names a browser to open automatically once the server is up. These switches combine with exactly one action: --start brings the server up, --stop shuts it down, and --restart does both in sequence.

## Example

The next line serves the current repository on port 8080, limited to the local machine, and opens nothing in a browser:

```
git instaweb --local --port=8080 --start
```

Visit the address the command prints in a browser on the same machine. When you are finished, run the same command with --stop in place of --start to release the port.

## Keeping track of the server

The server runs in the background after the command returns, so it is easy to forget. A later session may find the port still occupied and report that it cannot bind. Stopping the server cleanly avoids that, and restarting it is the right move after changing the repository's configuration or gitweb settings, since the running process may have read the old values.

Run the stop action from the same repository directory you started in. The command manages the server on behalf of the repository it runs in, so invoking it from a different project can lead it to look for a server that does not belong to the project you have in mind.

## Supported servers

The helper can launch more than one web server. Its script has traditionally recognized lighttpd, apache2, and webrick, and the -d option names the one to use. Confirm that the server you name is installed first. If it is not, the server never starts and no page loads, so the failure shows up only when you try to open the address.

## Pitfalls

Leaving the server listening on all interfaces is the biggest risk. Someone else on the network could then read the repository, including any history you assumed was private. The -l switch is the safeguard, so use it unless you have a specific reason to expose the page.

A second trap is assuming the default server is the one you installed. If the command selects a different server than expected, the module path or port may not behave as you anticipate. Pass -d explicitly when the environment is mixed, so the result is predictable.

Finally, instaweb is meant for inspection, not publication. It has no access control of its own, and the pages it generates are not hardened for public traffic. For anything beyond a personal review, use a dedicated web host with proper controls.
