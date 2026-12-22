# git remote-http: plain HTTP remotes, smart and dumb
Git's remote-http helper serves http:// remotes, which send repository traffic without encryption, and it chooses between the smart and dumb protocols based on what the server answers.
Plain HTTP is acceptable for read-only mirrors on a trusted network and for local testing. For anything carrying credentials or private code, use the encrypted form of the same transport. The sections below describe the two protocol modes, the settings that change behavior, and a short example.

## Smart and dumb modes
A smart server answers a request for the advertisement of refs with a Git-specific response. The client and server then negotiate which objects to send, which keeps transfers small and allows pushes. A dumb server offers only static files: a list of refs and packed objects that the client downloads and assembles itself.

The helper tries the smart form first. If the server does not answer that way, it falls back to the dumb path. Fallback works for reading but not for writing, since a dumb server has no way to accept updates.

To force the dumb path, set the GIT_SMART_HTTP environment variable to 0 for one command. This is useful when a proxy rewrites the smart responses and corrupts them.

## Settings that change behavior
Several http.* keys tune the request layer:

- http.extraHeader adds a header to every request, which is how some gateways expect tokens to be passed
- http.postBuffer sets the size threshold above which a push uses chunked upload rather than buffering the whole body
- http.followRedirects controls whether the client follows a redirect to a different location
- http.proxy routes requests through an intermediate proxy

Settings can be scoped to one server by putting the URL prefix between http and the key name, so a single setting does not leak into unrelated requests.

## Worked example
Fetch a repository served over plain HTTP on a local network, first with the default negotiation and then forcing the dumb path to compare:

```sh
git ls-remote http://intranet.example.com/tools.git
GIT_SMART_HTTP=0 git ls-remote http://intranet.example.com/tools.git
```

If both commands print the same refs, the server handles both modes correctly. If they differ, the smart response is being altered in transit, and the dumb result is the one to trust until the proxy is fixed.

## Choosing a mode deliberately
Forcing the dumb path is a diagnostic, not a daily setting. The dumb path downloads each pack in full and gives up negotiation, so it costs bandwidth on large histories. Set the variable on a single command and let the default negotiate for normal use.

## Mistakes to avoid
- Sending credentials over http://. Anyone on the path can read them, and the helper will not warn you.
- Expecting a push to succeed against a dumb server. Writes need the smart protocol.
- Forgetting that http.extraHeader values are stored in plain text in the configuration file, so tokens should live in a file readable only by you.
- Running a large clone with the dumb path and assuming it is as quick. Every pack is a separate download in that mode.
- Treating a redirect as harmless. A redirect to a different host can move the whole conversation somewhere new, so check the final URL in the trace before trusting its refs.

When behavior is unclear, `GIT_TRACE_CURL=1` prints each request and response header. Compare the path and status of the advertisement request against what you expected; that single line usually reveals whether a proxy or a rewrite rule changed the server's answer.
