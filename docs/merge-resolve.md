# git merge-resolve: the conservative three-way strategy for two heads

The resolve strategy runs a plain three-way comparison of two heads with no rename detection, which makes it narrow in what it accepts but predictable in what it does.

## What it is

Resolve is one of the built-in strategies that git merge can be told to use with -s. It takes exactly two heads, computes a single merge base, and then applies a three-way content merge to each path. Because it does not try to follow renames or to combine several merge bases, it avoids a class of surprising results that the more elaborate strategies can produce. The trade-off is that it cannot follow a file that moved on one side, so such a file will be reported as a removed path plus a separate new path.

## When to pick it

Resolve fits repositories where paths rarely move and where a reviewer wants the merge to do exactly what a line-by-line comparison would show. It is also a useful fallback when another strategy behaves oddly on a particular history and you want to isolate whether rename detection is the cause. Because it does less work, it can finish quickly on a tree with very many files, but that speed matters only if you have measured a problem.

Because the scope is narrow, a careful reviewer can take the list of deletions and additions the merge reports and match renamed paths by hand. That keeps every rename decision visible in the review instead of hidden inside a heuristic.

## Example

```sh
git switch docs/reorganize
git merge -s resolve main
git status --short | head -20
```

The status output shows which paths were changed, added, or left conflicted. If a file you expected to see in the merge is listed as both deleted and untracked, that is the signature of a rename that resolve did not follow, and you can complete the merge by moving the content by hand or by switching back to the default strategy.

The example reads status rather than the log because status lists the conflicts and any rename gaps directly, which is the information a reviewer needs before deciding whether another strategy would serve the branch better.

## Limitations

Resolve takes no -X values, so there is no equivalent of ignoring whitespace or biasing conflicts toward one side. It also cannot merge more than two heads; for that you need the octopus strategy, which carries its own restrictions. Because the merge base is computed from one pair of commits, a history with several equally good bases may yield a merge that differs from what the default strategy would have produced, and it will not attempt the virtual-base construction that handles criss-cross merges.

Conflict markers use the same layout as those from other strategies, so tools that parse markers keep working. The labels follow the usual format, with the branch names taken from the command line, which makes the markers easy to attribute during a review.

## Pitfalls

Expecting resolve to preserve file identity across a rename is the most frequent mistake, and it leads to duplicated files. Another is assuming it is always safer; it is only more conservative about renames, and it still reports real conflicts the same way. Finally, scripts that pin this strategy should note that a future Git release could change the default options or the set of accepted strategies, so the pin should be documented next to the command rather than left implicit.
