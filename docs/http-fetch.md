# git http-fetch

git http-fetch downloads a commit and the objects it depends on over plain HTTP, using the older dumb transport that only needs a server able to serve static files.

## When the dumb transport applies

The dumb transport works with any web host that can serve files, because the client reads the repository's own layout directly. It looks for the pack index and loose objects through paths such as objects/info/packs and fetches what it lacks one object at a time. Smart servers answer with a negotiated pack, which is far more efficient. Because the dumb transport requests each missing object or pack file separately, latency adds up quickly on a distant host, so the transfer can feel slow even when the data volume is modest. The dumb transport is mostly a fallback for hosts that cannot run git-aware code. Modern git commands choose the smart protocol automatically when it is available, so you will seldom call http-fetch yourself.

## Server preparation

A repository served this way must be prepared on the server side. Running git update-server-info in the repository writes the info/refs file and the pack listing that the client reads first. Without those files, the client cannot discover which objects exist, and the fetch fails before it begins. The step must be repeated whenever refs or packs change, which is why dumb hosting suits repositories that rarely update.

## Usage shape

The synopsis is git http-fetch followed by options, then either a commit identifier or one of the batch forms, and finally the URL of the repository. The usage line shows -v for verbose progress, -w for naming a ref to update, and --recover for attempting repair of an interrupted local copy. The --stdin form reads commit identifiers from standard input, and --packfile=<hash> fetches one named pack directly.

## Example

Fetching a specific commit with verbose output looks like this:

```
git http-fetch -v 3f1c2a9d0b7e4c58a6d1f0e2b9c7a4d5e8f01234 https://example.com/repos/project.git/
```

The identifier must be a full commit name, and the URL should point at the repository root that contains the objects and info directories. The command writes the retrieved objects into the local object database. It does not check out files or move any branch, so you still need to update refs yourself.

## Finding commit names

A dumb server publishes the refs it knows about in a file under its info directory, and a client reads that file to learn which commit identifiers are available. Tools that read the same file, including git ls-remote pointed at the URL, give you the names to pass to this command. Naming a commit the server did not advertise is a guess, and the transfer fails if its objects are absent from the server.

## Problems you may meet

If the transfer stops partway, the local repository can hold a partial set of objects. Passing --recover asks the command to try to repair that state, but the result should still be verified with git fsck before anyone relies on it.

A 404 response usually means the server has not generated the info files, not that the commit is missing. Check whether objects/info/packs exists on the host before blaming the URL. A repository that works fine for browsing over the smart protocol may still lack those files, because smart servers do not need them.

Finally, the dumb transport offers no authentication of its own. Credentials, when required, come from the web server in front of the files, and the client must send them in the usual way.
