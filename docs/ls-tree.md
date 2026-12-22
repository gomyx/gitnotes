# git ls-tree

ls-tree prints the entries of a tree object, giving the mode, type, object name, and path of each item, either for one directory level or, with -r, for an entire snapshot.

## Reading the columns

Each output line has four parts: the file mode in octal, the object type (blob for files, tree for directories, and commit for submodule entries), the object name, and the path. Directories appear as tree entries and are not expanded unless you ask for recursion. The tree-ish argument can be a commit, a tag, or a tree, and git resolves commits and tags down to their trees before listing. Because the command reads stored objects, it works without a checkout of that revision.

## Walking the whole snapshot

The -r flag descends into subdirectories and lists every blob. The -t flag combined with -r also shows the intermediate tree lines, which helps when you want the directory structure as well as the files. The -d flag does the reverse of recursion for a different purpose: it shows only trees, which gives a quick map of folders without their contents. The --full-tree option lists the entire tree regardless of the current subdirectory, and it implies --full-name so that paths begin at the repository root.

## Example

A recursive listing of file names at a point in history, limited to one folder, looks like this:

```
git ls-tree -r --name-only HEAD~2 src/
```

The --name-only switch drops the mode, type, and object columns so that only paths remain. Each path is printed relative to the current directory by default, so run the command from the repository root if you want the paths to match what git log shows.

## Output for scripts

The -z flag ends each record with a NUL byte rather than a newline. Paths containing unusual characters, including newlines, then survive intact when a script reads the output. The --format option accepts a template that gives full control over the fields, which is more stable than parsing the default layout. The -l flag adds the object size, which is useful for finding large blobs, and --abbrev limits how many digits of each object name appear.

Object names in the default output are abbreviated to a sensible length. Pass --abbrev with a number when a script needs a fixed width, or use --no-abbrev to print the full name. The full names are longer but avoid ambiguity when you compare them against other tools.

## Comparing two revisions

Running ls-tree on two commits and comparing the output shows which blobs changed, since each blob line carries its object name. That is a lighter alternative to a full diff when you only need the set of changed paths. For scripts, git diff-tree is the purpose-built tool for the same comparison and is the better choice.

## Pitfalls

Forgetting -r is the most frequent mistake. Without it the listing stops at the top level, so a search for a nested file appears to find nothing. Check the depth of the output before concluding that a file is absent from a revision.

Path arguments are interpreted relative to the current directory unless --full-tree is given. Running the command from a subfolder with a path of src/ therefore looks for src/src/ and returns nothing. Either run from the root or add --full-tree.

Finally, ls-tree shows what a commit stored, not what is on disk now. Uncommitted edits, staged changes, and untracked files never appear in its output. Use git ls-files when the index or working tree is the subject of the question.
