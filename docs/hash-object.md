# git hash-object

hash-object turns the bytes of a file or a stream into the object name Git would assign to them, and it can also store those bytes in the object database as a loose object.

## What is being hashed

Git does not hash raw content alone. It prefixes the data with a header naming the object type and the byte length, then computes the digest over that combined text. Two byte-identical inputs produce the same name only when they are hashed as the same type, because the type word is part of what gets digested. The -t option selects the type, and blob is the default, which suits ordinary file contents. Trees, commits, and tags are also accepted, but feeding arbitrary bytes into those types usually produces an object that later checks will reject.

## Filters and paths

When hashing a file, the command applies the same clean filters and line-ending conversions that git add would, based on attributes configured for the path. The --path option tells it which path's attributes to consult when the data comes from somewhere else, such as a temporary file. The --no-filters option hashes the bytes exactly as they sit on disk. Use it when you need the object name of the literal file rather than the one that would be staged.

## Storing and reading

Without -w the command only computes the name and prints it. Adding -w writes the object into .git/objects so later commands can read it. Standard input is read when you pass --stdin, and --stdin-paths reads a list of file names, one per line, which is useful when many files need hashing at once. The --literally option skips validation entirely and is meant for building deliberately malformed objects while testing repository tools. Do not reach for it in normal work.

## Example

The next pipeline hashes a short string without creating any file:

```
printf 'hello\n' | git hash-object --stdin
# ce013625030ba8dba906f756967f9e9ca394464a
```

The trailing newline matters. printf with the \n escape includes it, and the digest above reflects that exact six-byte input. Using echo in a shell that appends a newline by default gives the same result, but writing the bytes explicitly with printf makes the intent clear to the next reader.

## Checking what was stored

After a write with -w, the object can be examined with git cat-file. Running git cat-file -t on the printed name reports its type, and git cat-file -p prints its contents. This is the quickest way to confirm that the object landed where you expected, and it also helps when comparing a hash computed elsewhere against the one a repository holds.

## Bulk hashing

With --stdin-paths the command reads one file name per line from standard input and prints one object name for each. Pairing that with -w stores the whole batch in a single invocation, which avoids starting the program once per file. Paths containing newlines cannot be represented in that line-oriented form, so keep such names out of the list or hash them individually.

## Mistakes

Running the command with -w only to test a value leaves a permanent loose object behind. The object is harmless, and garbage collection eventually prunes unreferenced loose objects, but until then it clutters the object directory during debugging.

Hashing a file with filters enabled and comparing the result against a hash produced by a separate tool is another frequent source of confusion. The two values differ whenever a clean filter or a text conversion changes the bytes. Add --no-filters to both sides before comparing.

Finally, remember that the command does not check that content is well formed for its declared type. It will happily hash a text file as a tree. The result is a valid name for the bytes, but a repository will refuse to treat it as a tree.
