# git commit-graph: a precomputed index of commit ancestry

The commit-graph file is a binary cache stored inside the object database that records each commit's parents and generation numbers, so that history walks can avoid reading every full commit object.

## Where the file lives

By default the graph is written to a single file under the objects directory, in a subdirectory called info. Repositories that enable split graphs keep a chain of smaller files in the same place, and a small file named for the chain points to them. Because the file is derived entirely from commit objects, deleting it is always safe: git simply falls back to reading commits directly, though history operations become slower. Nothing about it is versioned or shared through the remote, so each clone builds its own copy.

## Writing and verifying

The write subcommand creates or updates the graph. The `--reachable` option asks for every commit reachable from any ref, which is the normal choice for a full index. The verify subcommand checks the file against the commit objects it describes and reports any mismatch, which is a quick way to confirm that a graph was not damaged by a copy or a crash. Verification reads a lot of data, so it is better suited to occasional checks than to a hook.

```sh
git commit-graph write --reachable --changed-paths
git commit-graph verify
```

## Changed-path filters

The `--changed-paths` option stores extra data that records which paths each commit touched, in the form of compact filters. Path-limited history commands such as a log restricted to one directory can then skip commits that obviously did not change that path. The cost is a larger file and a slightly longer write, and the benefit is most visible in large monorepos where most commits touch unrelated directories.

## Split graphs for large histories

The `--split` option writes the index as a chain of layers rather than one monolithic file. Each new write adds a layer, and the chain is merged periodically, which keeps incremental updates cheap when history grows quickly. For a small project a single file is simpler to reason about, and there is rarely a reason to split until the file becomes large enough that rewriting it on every fetch is noticeable.

## Keeping the graph current

The garbage collector writes a graph after it repacks, and that behaviour is controlled by the gc.writeCommitGraph setting, which is enabled unless you turn it off. Fetching can also update the graph when the fetch.writeCommitGraph setting is enabled, which is not the default. A graph that predates recent commits is still valid for the commits it covers, so git reads the newer objects directly for the rest. Stale data is not corrupting, but it wastes the speed that the file was supposed to provide.

## When the graph helps and when it does not

Operations that walk ancestry benefit most, including merge base computation, reachability checks during fetch, and log commands with a graph-based ordering. Commands that read file contents, such as diff or blame, gain nothing from the graph, because they need the trees and blobs anyway. If a timing comparison shows no difference, the graph is not the bottleneck and can be removed without regret.

When only a handful of commits are new, the write subcommand accepts the --stdin-commits option, which reads a list of commit hashes from standard input and indexes just those commits along with their ancestors. Piping the output of a log command that prints bare hashes into it keeps an incremental update quick on a large history.
