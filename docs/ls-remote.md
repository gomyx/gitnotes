# git ls-remote

ls-remote asks a remote repository for its list of references and the commits they point to, without fetching any history or touching the local repository.

## What the output contains

Each line holds an object name followed by a reference name, such as a branch under refs/heads or a tag under refs/tags. Annotated tags also produce a second line with a caret suffix that names the commit the tag peels to. That peeled entry is what you want when you need the commit behind a release tag, and the --refs flag omits these peeled lines for a cleaner list. The command reports only what the remote advertises, so references the server hides are invisible to it.

## Narrowing the listing

The -b and --branches switches restrict output to branches, and -t or --tags restricts it to tags. The --refs flag removes peeled entries as already described. Patterns after the remote name match against the tail of each reference name, so a pattern such as release/* selects matching branches without naming the full path. The --sort option orders results by a field you choose, and --symref also shows what a symbolic reference, such as HEAD, points to.

## Example

To see the tags a remote currently publishes, without any local side effects, run:

```
git ls-remote --tags origin
```

The command contacts the URL configured for origin and prints one line per tag. Nothing is downloaded beyond the advertisement, so the operation is quick even on a large repository, and it leaves your working tree and refs exactly as they were.

## Scripting with the exit status

By default the command exits successfully even when no references match. The --exit-code option changes that: when nothing matches, the exit status becomes 2. This makes the command useful as a guard in scripts, for example to verify that a release tag exists before a deployment step proceeds.

The --quiet flag suppresses the echo of the remote address, which is handy when the output feeds another tool. The --get-url flag prints the URL that would be used after applying url.<base>.insteadOf rewrites, so you can confirm which address a rewrite produces without contacting the server.

## Comparing with fetch

A fetch brings down objects and updates remote-tracking branches, whereas ls-remote only reads the advertisement and stores nothing. Run ls-remote first when you want to decide whether a fetch is worth doing, for example to see whether a tag exists or a branch has moved. The object names it prints are the same ones a later fetch would bring down, so you can compare them against what your repository already holds.

## Traps

A common misreading is treating the peeled caret entries as separate tags. They describe the same tag, reached one level deeper, so counting lines gives inflated numbers. Use --refs or filter the caret lines out before counting.

Another trap is assuming the output matches your local clone. The remote can be ahead of you, and branches you deleted locally may still exist on the server. Compare the two only after a fetch, and treat ls-remote as a view of the server's current state.

A remote given as a local path or as a file URL is handled the same way, so the command works against a repository on the same machine without any network involved. Finally, authentication prompts or connection errors come from the transport, not from the command's logic. An unreachable host fails before any listing is printed, so an empty result is not the same thing as a successful query that found nothing. Check the exit status to tell them apart.
