# git http-push

git http-push sends objects and updates branch references on a remote repository through WebDAV, using the dumb HTTP transport that predates the smart protocol.

## What it needs from the server

A dumb push is only possible when the remote accepts WebDAV requests with write permission for the repository path. The client creates object files and then writes the refs it is publishing, so the server must allow those file operations. Read-only hosts cannot receive a dumb push. After a push finishes, the server must regenerate the info files that describe its packs and refs, typically by running git update-server-info. A remote that skips that step still stores the new objects, but other clients will not discover them.

## Usage

The synopsis is git http-push, optional switches, then the remote URL, followed by any heads to publish. The switches visible in the usage line are --all, which sends every local branch; --dry-run, which reports what would be sent without sending it; --force, which allows a ref to move in a way that discards history on the remote; and --verbose, which prints progress as the transfer runs.
## Example

A dry run is a sensible first step, because it shows the objects and refs involved without changing anything on the server:

```
git http-push --dry-run --verbose https://example.com/dav/repos/project.git main
```

Once the output matches expectations, remove --dry-run and run the same line again. The branch named main is then published to the remote, and the objects needed to reach it are uploaded first.

## Why it is rarely the right tool

Ordinary git push uses the smart protocol whenever the remote offers it, and that path negotiates a minimal set of objects, sends them as a pack, and updates refs atomically. The dumb push has no such negotiation, so it sends more data and can leave the remote partly updated if the connection drops midway. Choose it only when the host gives you WebDAV and nothing better.

## Choosing what to publish

Naming heads explicitly is safer than --all in a shared repository. The --all switch publishes every local branch, including experiments you may not want anyone else to see, while a short list limits the upload to the work you intend. The same restraint helps when a remote already holds branches that you have no reason to touch, because a narrow list leaves those branches exactly where they were.

## Confirming the outcome

After the push, the remote should advertise the new commit when asked for its refs. Running git ls-remote against the same URL, with the branch named as a pattern, shows whether the server regenerated its info files. If the branch appears there but other clients still see the old commit, the server most likely needs update-server-info run again.

## Pitfalls

Force pushing over this transport works the same as elsewhere, so --force deserves the same caution. It can overwrite a ref that someone else has advanced. Confirm the remote's current state with git ls-remote before passing the flag.

A failure that mentions locking or a 403 response often traces back to the WebDAV permissions on the server rather than to git itself. Ask the administrator to confirm write access on the repository directory before retrying.

Also remember that dry runs do not contact the server to create anything. A clean dry run is good evidence that the local refs are sensible, but it cannot tell you whether the remote will accept the upload.
