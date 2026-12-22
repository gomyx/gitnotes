# git http-backend

git http-backend is a CGI program that a web server runs to answer smart HTTP requests for Git repositories, and people rarely invoke it by hand.

## Its place in a server

The program reads its instructions from environment variables set by the web server, then writes an HTTP-style response to standard output. A front end such as a general-purpose web server maps incoming URLs onto this program, and the program decides which repository and which operation a request refers to. It serves both the smart protocol, used by modern clients to negotiate what to transfer, and the older dumb protocol, which only hands out static files that the repository already contains.

## Variables it reads

Several variables control its behavior. REQUEST_METHOD and PATH_INFO identify the request and the repository path inside it, and QUERY_STRING and CONTENT_TYPE carry the rest of the request. GIT_PROJECT_ROOT sets the directory under which repositories live. GIT_HTTP_EXPORT_ALL makes every repository under that root available, which is convenient on a trusted network and risky on a public one. Without it, a repository is served only when it contains a git-daemon-export-ok file. REMOTE_USER names the authenticated user, and the program uses it when deciding whether pushes are permitted.

## Pushes and authentication

Fetching and pushing are treated differently. Reading a repository is allowed under the export rules above. Writing is refused unless the http.receivepack setting permits it or the server has supplied an authenticated user through REMOTE_USER. This default keeps an anonymous visitor from modifying repositories by accident. Authentication itself is handled entirely by the web server in front of the program, so the server's access controls are the real gatekeeper.

## Trying it on the command line

Running the program with no environment set produces an error and a 500 status line, because no request arrived. To see a realistic response, supply the variables that a server would normally pass:

```
env GIT_PROJECT_ROOT=/srv/git GIT_HTTP_EXPORT_ALL=1 \
  REQUEST_METHOD=GET PATH_INFO=/project.git/info/refs \
  QUERY_STRING=service=git-upload-pack git http-backend
```

The response begins with header lines, a blank line, and then the advertisement of refs for the repository at /srv/git/project.git. Treat this as a debugging aid for path mapping, not as a substitute for a real server.

## Reading the response

The headers that come back identify what the client asked for. A request for the advertisement of refs returns a content type that names the service, and a client uses that type to confirm it reached the right endpoint. Dumb-protocol files come back with their own types and involve no negotiation at all. When a response looks wrong, compare the status line and the content type against what the request should have produced before changing any configuration.

## Mistakes that cause trouble

The most common error is a path mismatch. PATH_INFO must name a path that resolves under GIT_PROJECT_ROOT, and a trailing slash or a missing .git suffix can send the request to a directory that is not a repository. The response then looks like a generic failure, which makes the cause hard to see in logs.

Exporting everything with GIT_HTTP_EXPORT_ALL on a shared server is another frequent regret. It publishes private branches and history along with the public ones. Enable it only for a root that holds repositories you are content to expose.

Finally, do not assume that enabling push means it is safe. Pushing over HTTP still depends on the authentication the front end enforces. If that layer accepts anonymous traffic, the receivepack setting turns a read-only mirror into a writable one.
