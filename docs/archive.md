# The git archive command

`git archive` writes the contents of a tree-ish, such as a commit, tag, or branch, into a single tar or zip file. It is the usual way to produce a release tarball from a repository without copying the working directory, which may hold untracked or uncommitted files.

## What gets included

The archive reflects the committed tree at the named revision and nothing else. Uncommitted edits, ignored files, and untracked files are left out. Limiting the archive to some paths is done by listing them after the tree-ish. Two attributes in `.gitattributes` adjust the result. `export-ignore` excludes a path from archives, which suits test fixtures and CI configuration. `export-subst` expands placeholders such as `$Format:%H$` inside a file, letting the archive embed the commit it came from.

## Common invocations

Choose the format with `--format`. Tar is the default, and `zip` is available in the same way. The prefix option puts every entry under a leading directory, which is what most consumers of a release tarball expect:

```sh
git archive --format=tar.gz --prefix=widgetkit-2.4.0/ -o widgetkit-2.4.0.tar.gz v2.4.0
```

The tag name resolves to the commit it points at, so the archive captures that exact state even if branches have moved on. Using a branch name instead would capture whatever that branch points at when you run the command.

Other useful flags include `-v`, which lists archived files on standard error, and `--mtime`, which sets a fixed modification time on every entry. A fixed time helps when you want two runs to produce byte-identical output.

## Remote archives

The `--remote` form asks another repository for an archive without a full clone. It requires that the remote allow archive uploads over the protocol, and many hosting services turn this off. Confirm the capability before building a process around it, and fall back to a local clone when it is unavailable.

## Verifying the output

After writing an archive, list its contents with `tar -tzf` or `unzip -l` before publishing it. Check that the prefix appears once at the root and that the top-level entries match what the release should contain. Attributes come from the committed tree by default. The `--worktree-attributes` option reads `.gitattributes` from the working directory instead, which matters when the rule you are testing has not been committed yet.

## Controlling the file list

Paths listed after the tree-ish restrict the archive to those paths, which suits shipping a documentation directory or a single plugin. Combine that with `--prefix` so the extracted layout stays predictable. The `-NUM` option sets the compression level for formats that support it, so a larger number trades time for a smaller file. Check the result with the listing command before publishing, since a path filter that matches nothing produces an archive with no content and no error.

## Mistakes to avoid

Do not expect the archive to contain generated files that you build locally but never commit. Run the build first, then package the result separately, or include the artifacts in a dedicated release directory.

Do not forget the prefix when consumers expect one. A tarball that unpacks its files straight into the current directory is awkward to handle and can overwrite unrelated files.

Do not assume `export-subst` expansion matches what `git log` prints for every placeholder. Use the placeholders documented in `gitattributes` and check the output once after adding them.

Do not use archive to back up a repository. It captures one tree and drops history, reflogs, and stashes. A bundle or a mirror clone preserves much more.
