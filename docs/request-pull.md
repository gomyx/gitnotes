# git request-pull: composing a pull request message for a maintainer
git request-pull prints a plain-text summary that asks an upstream maintainer to pull a branch, listing the commits that branch adds and the public address where they can be fetched.
Nothing is sent by the command itself. It writes the message to standard output, where it can be pasted into a mailing list post, a ticket, or a message to a maintainer. The sections below explain the message contents, the patch option, a worked example, and the mistakes that make a request unusable.

## What the message contains
The output opens with a line naming the starting commit, followed by the repository address and the branch name to fetch. It then gives a shortlog of the commits between the starting point and the tip, grouped by author. A diffstat closes the message, showing which files changed and by how much.

The starting point is the commit the maintainer already has. Choosing it well matters more than any other detail, because the shortlog and diffstat are computed from it.

## The -p option
Adding -p appends the full patch to the message. Use it when the recipient may not be able to reach the repository address, for example when reviewing offline or from a mail archive. Without it, the message is shorter and points the maintainer at the tree to inspect.

## Worked example
Publish a branch, then produce the request from the remote-tracking base to the branch tip:

```sh
git push origin feature/parser
git request-pull origin/main https://git.example.com/you/project.git feature/parser
```

The second argument must be the address the maintainer can reach, not a local path. The third argument names the branch that the address will serve. If the tip on the remote differs from the local tip, the message describes the remote, which may not be what you intended, so push first and then generate the request.

Adding -p to the same invocation writes the patch below the summary, and redirecting standard output to a file, as in `> pull-request.txt`, keeps the message for review.

## Preparing the branch
Make sure the starting commit is an ancestor of the branch and is present in the upstream history. If the base is a local branch the maintainer has never seen, the shortlog will include commits they cannot reconcile. Rebase onto the published base first, then regenerate the message.

Keep the branch stable after sending. A force push changes the tip, and a maintainer who fetched the old one will see a mismatch when they compare notes.

## Reading the shortlog
Commits in the shortlog are grouped under their authors, so a reader can see at a glance who contributed. Titles come from the first line of each commit message, which means a vague title reads poorly in the request. Fixing titles before generating the message costs less than correcting them afterward in a reply.

## Mistakes to avoid
- Giving a local file path as the address. The maintainer cannot fetch from it, and the message looks fine until they try.
- Using a starting commit that is not in the maintainer's history. The shortlog then covers far more than the change itself.
- Generating the message before pushing. The address and branch name then point at nothing the recipient can use.
- Forgetting that the message reflects the state at generation time. Any later commit needs a new request.
- Sending the message without checking the diffstat. An unexpected file in the list is the quickest way to catch a stray commit.

When the request is ready, confirm the advertised tip with `git ls-remote origin feature/parser` and compare it to `git rev-parse feature/parser`. Matching values mean the message and the remote agree.
