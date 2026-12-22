# git interpret-trailers

interpret-trailers reads a commit message or any similar block of text and adds, rewrites, or lists the trailer lines at its end, such as Signed-off-by and Reviewed-by.

## What counts as a trailer

A trailer is a line of the form key, a colon, and a value, placed in the final paragraph of a message. The command locates that block, checks whether the lines qualify, and then edits or reports them. Text separated by a line containing only three dashes is treated as the end of the message proper, so anything after that divider is ignored unless --no-divider is given. Configuration under the trailer namespace can predefine keys, aliases, and default placement, and those settings apply to every run unless --only-input is set.

## Adding a trailer

The --trailer option takes a key and value and inserts them into the message. The --where option decides whether the new line goes at the start or end of the existing trailers, and --if-exists and --if-missing control what happens when a trailer with the same key is already present or absent. These controls make the command safe to run repeatedly, because a second run can be told to leave an existing line alone rather than duplicating it.

## Example

Listing a commit's trailers without changing anything is the most useful everyday form:

```
git log -1 --format=%B | git interpret-trailers --parse
```

The --parse switch is shorthand for three other switches together: --only-trailers, --only-input, and --unfold. The result is a clean list of key and value pairs, with multi-line values flattened onto one line each, which suits grep or a small reporting script.

## Editing in place

The --in-place flag rewrites a file rather than writing to standard output. It is the natural choice when a hook or a commit template needs a trailer added before the message is saved. Run it on a copy first when the file is important, because the rewrite replaces the content without a backup.

Trailer handling inside git commit itself follows the same rules, so the command is useful for preparing messages outside a commit. A common pattern is a commit-msg hook that appends an identifier taken from the branch name, with --if-exists set so that a repeated run does not add the identifier a second time.

## Predefining trailers in configuration

Trailers used repeatedly can be described once in configuration instead of on every command line. The trailer.<token>.key setting names the key that a token expands to, and trailer.<token>.ifexists sets the default behavior when that trailer is already present. These settings apply to every run unless --only-input is given, so check your configuration before wondering why an unexpected trailer appears.

## Pitfalls

Forgetting that --parse implies several other flags can surprise you. Combining it with --trailer may not behave as you expect, because the parse mode outputs only existing trailers. Use the explicit switches when you need to both add and list in one run.

A second mistake is putting a trailer above the final paragraph. The command treats text in an earlier paragraph as body content, so a key-value line there is ignored, and the trailer you meant to add lands somewhere unexpected. Check the position of the block before relying on the output.

Finally, the divider rule catches people who paste a patch below a message. Everything after the divider is outside the message for this command's purposes. If your trailers seem to vanish, look for a stray divider line near the top.
