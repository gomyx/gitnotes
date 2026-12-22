# git mktag: building an annotated tag object from text on standard input

git mktag reads the body of a tag object from standard input, checks that it is well formed, writes it to the object database, and prints the hash of the new tag, without creating any reference to it.

## Input format

The input is a header section followed by a blank line and then the tag message. The required header lines name the object being tagged, its type, the tag name, and the tagger identity with a timestamp. Each line uses the same field layout that git cat-file prints for an existing tag, so the easiest way to learn the format is to dump a known annotated tag and read it. The object line carries the complete hash, and the type line holds the kind of object it points to, such as commit, tree, or blob.

## Validation

The command refuses input whose fields are missing, out of order, or malformed, and it reports the first problem it finds on standard error with a non-zero exit status. Because it validates structure rather than meaning, it cannot tell whether the named object exists in a useful sense or whether the tag name is one a team wants; it checks only that the tag object would be readable. A tag written this way is not visible to git tag until a reference points at it, which is why the next step is always to create the reference.

Because the command is strict about layout, a practical approach is a small function that formats the header from variables, pipes the text through the command, and checks the exit status before any reference is updated. That keeps a malformed tag from ever becoming visible.

## Example

```sh
target=$(git rev-parse HEAD)
tagobj=$(printf 'object %s\ntype commit\ntag rc-candidate\ntagger Release Bot <release@example.invalid> 1767225600 +0000\n\nCandidate build for review\n' "$target" | git mktag)
git update-ref refs/tags/rc-candidate "$tagobj"
git cat-file -p rc-candidate
```

The example uses a reserved placeholder address and a fixed timestamp so the input is reproducible. In real use the tagger line should carry your actual identity and the current time. The update-ref command is what makes the tag visible to other commands, and cat-file then prints the object back for a check.

## When this is useful

Scripts that build tags for reproducible releases sometimes need to choose the tagger and timestamp exactly, which the usual tag command makes awkward when it runs non-interactively. The plumbing approach also avoids opening an editor for the message. Tooling that copies a tag from one repository to another can read the original object, edit a field, and pass the result through this command.

## Pitfalls

Forgetting the blank line between the header and the message is an easy error that produces a confusing failure message. Writing a tag that points at an object that lacks a local copy creates a tag that other commands will eventually complain about, so confirm the target first. Finally, the command does not sign the tag, so a signature must be added to the message by whatever process produces the input, and the signature block must follow the format git expects.

Checking the result afterward is cheap. The type option of cat-file reports the object as a tag, and listing the tag name with git tag once the reference exists confirms that it is visible. Both checks only read data, so they are safe to run in any repository state.
