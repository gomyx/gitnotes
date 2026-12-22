# Transport helper remote-ext

`git remote-ext` is a transport helper that lets git exchange data with a repository through an arbitrary command, selected with an `ext::` URL, and it is disabled by default because that command runs on your machine with your privileges.

## How the URL is interpreted

An `ext::` address contains a command line rather than a host name. Git splits it into words and runs the first word as a program, passing the remaining words as arguments. Within those arguments, the placeholder `%S` is replaced by the name of the service git needs, which is either `git-upload-pack` when fetching or `git-receive-pack` when pushing. The helper then speaks the normal git protocol over the standard input and output of that command, so anything that can carry those bytes can act as a transport.

The most common use is reaching a repository through a tunnel or a jump host that git has no native support for. Because the transport is simply a process, the same mechanism can also wrap a shell session or a container exec, which is where its flexibility and its risk both come from.

## Enabling it

The helper is governed by the `protocol.ext.allow` setting. Its accepted values are `never`, `user`, and `always`. The `user` value allows the helper only when the address was given directly by the person running the command, rather than arriving from a submodule definition or another automated source. `always` removes the restriction entirely. Leaving the setting at its default means an `ext::` address will be refused, which is the intended state for almost everyone.

Enable the helper for a single command with the `-c` option, rather than changing the global configuration, so the permission expires as soon as the command finishes.

## Worked example

Cloning through an ssh hop to a host that is reachable only from a build machine looks like this:

```shell
git -c protocol.ext.allow=always clone "ext::ssh build.example.internal %S /srv/git/tool.git" tool
```

Git runs `ssh build.example.internal git-upload-pack /srv/git/tool.git` and treats its output as the remote side of the clone. The local directory `tool` is then created as a normal clone, so later fetches and pushes reuse the same address without needing the `-c` option again. Once the helper is permitted for that address, you only need to repeat the setting when you change the address.

## Security notes

Treat `ext::` addresses as code. The command in the URL runs without a sandbox, so a malicious address can execute anything your user account can. That is the reason the default refuses them, and the reason the `user` value is the most that should ever be allowed in a shared environment. Submodule URLs and configuration files that arrive with a cloned project are the main route by which such an address could appear unnoticed, so inspect `.gitmodules` before recursively cloning anything from an unfamiliar source.

Do not enable the helper globally to make one clone work. Scope the setting to the command that needs it, and remove any leftover configuration once the transport is no longer required, so that a later automated step cannot take advantage of a permission you forgot about.

The restrictive default matters most when an ext address reaches you indirectly, for example through a submodule definition or a clone started by a larger tool. When you need to reproduce such a problem, copy the address into a command you run yourself, so the permission applies to a step you can read and approve.
