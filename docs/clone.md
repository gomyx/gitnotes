# git clone: copying a repository and its history

Git clone creates a new local repository from an existing one, records the source as a remote named origin, and checks out the branch that the source marks as its default.

## What lands on disk

The command fetches every object reachable from the source's branches and tags, writes them into a new object store, and creates remote-tracking branches such as origin/main. It then creates a local branch that tracks the default branch and fills the working tree. If you give no target directory, git derives one from the last component of the URL and drops a trailing .git suffix. The source can be a URL, a local path, or an SSH address, and local paths are handled through hard links when possible, which makes copying a large local repository fast.

## Narrowing the history

Full clones are not always needed. The `--depth` option with a number produces a shallow clone that carries only that many commits per branch, which is ideal for CI jobs that only build the tip. Shallow repositories can be made complete later with `git fetch --unshallow`. The `--single-branch` option restricts the fetch to one branch and its history, and it pairs well with `--branch` when you only need a release line. The `--filter` option requests a partial clone, for example with a blob filter that defers file contents until they are read, and it only works when the server supports filtering.

## Choosing a branch or tag

The `--branch` option, short form `-b`, selects a branch or a tag as the checked-out revision. When you name a tag, the clone ends in a detached HEAD state, which is correct for reading a release but surprising if you intend to commit. In that case create a branch from the detached commit before you start editing. The `--origin` option renames the default remote from origin to something else, which helps when you later add a second remote and want the names to be distinct.

## Bare and mirror copies

A bare clone has no working tree and no index. It is the usual shape for a server-side repository or a backup target, and it is created with `--bare`. The `--mirror` option goes further by copying every ref, including notes and pull request refs on hosts that create them, and it configures the copy so that a fetch updates all refs as a direct mirror. Do not use a mirror as a place to work, because pushing and fetching behave differently from a normal clone.

```sh
git clone --depth 1 --branch v2.4.0 --single-branch https://example.org/team/tool.git tool-src
cd tool-src && git log --oneline | wc -l
```

## Pitfalls to avoid

A shallow clone looks complete until you run a command that needs history older than the cut-off, such as a blame over a long file or a merge base search. Diagnose that by running `git rev-parse --is-shallow-repository`, and unshallow the repository before doing history work. Embedding credentials in a URL leaves them in shell history and in the stored remote URL, so prefer a credential helper. Cloning into a directory that already contains files fails, so use an empty target. Finally, an interrupted clone leaves a partial directory behind, and removing it is safe because nothing outside that directory changes.

Hooks are not copied from the source. The new repository receives the sample hooks that the template directory supplies, so any custom hook must be installed again by hand. The no-checkout option, short form -n, performs the fetch and writes the configuration but leaves the working tree empty, which is useful when a sparse checkout is set up before the first files appear.
