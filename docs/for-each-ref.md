# git for-each-ref: listing refs with a custom format and filters

`git for-each-ref` prints every reference in the repository, such as branches, tags, and remote-tracking names, in a format you control, and it is the plumbing that most scripts use when they need to enumerate refs reliably.

## Patterns and selection

Without arguments the command lists all refs. A pattern argument restricts the output to names that begin with that prefix, so `refs/heads/` selects local branches and `refs/tags/` selects tags. Several patterns can be given, and a ref that matches any of them is printed. Because the match is a prefix match, a pattern without a trailing slash can select more than intended, which is worth remembering when names share a stem.

`--count=<n>` stops after the first `n` results, which combines well with sorting to find the most recent items. `--points-at=<object>` keeps only refs that resolve to the named object, useful for finding every tag on a release commit. `--merged[=<commit>]` and `--no-merged[=<commit>]` filter branches by whether their tips are reachable from a commit, which is how many people list branches that are safe to delete. `--contains` and `--no-contains` do a similar job in the other direction.

## Formatting with atoms

The `--format=<string>` option takes a template built from atoms, each written inside parentheses after a percent sign. Common atoms include `refname`, `refname:short`, `objectname`, `objectname:short`, `objecttype`, `subject`, `authorname`, `committerdate`, and `upstream:track`. Atoms with a colon accept a modifier, such as `committerdate:short` for a date without the time. Using atoms rather than parsing `git branch` output keeps scripts stable across releases.

`--sort=<key>` orders the output. A leading hyphen reverses the order, so `--sort=-committerdate` lists the most recently committed refs first. `version:refname` sorts tags in version order instead of lexicographic order, which is the right choice for release tags.

## Worked example

```
$ git for-each-ref --sort=-committerdate \
    --format='%(committerdate:short) %(refname:short) %(upstream:track)' \
    --count=5 refs/heads/
```

The output shows the five most recently updated local branches, each with the date of its tip commit and a tracking note such as `[ahead 2]` when it differs from its upstream. The `%(upstream:track)` atom prints nothing for branches without an upstream, which keeps the lines tidy.

To find release tags that contain a particular fix, combine `--contains` with a commit name and the `refs/tags/` pattern. The command then prints only the tags that include that commit in their history.

## Mistakes to avoid

Using the porcelain branch listing inside a script is a common mistake. Its output format is meant for people, and it changes with configuration. `for-each-ref` is the stable choice.

Forgetting that `refname` includes the full prefix, such as `refs/heads/main`, leads to confusion when comparing names. Use `refname:short` for display and the full form for comparisons.

Filters such as `--merged` evaluate reachability, not similarity. A branch that was squash-merged will not appear as merged, even though its content landed on the target, so do not treat the list as proof that work was integrated.

Finally, the `upstream:track` atom reflects the locally stored tracking state, which is only as current as your last fetch. Run `git fetch` before drawing conclusions about ahead and behind counts.
