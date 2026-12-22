# Collecting a bug report with git bugreport

`git bugreport` writes a plain-text file describing the environment in which Git is running, so that a maintainer or colleague can reproduce a problem without a long round of questions. It is meant to be attached to a report, which makes it worth knowing before you need it.

## What the report contains

The text file records the Git version, the build options, the platform and shell, and a set of configuration and repository details that bear on common failures. It does not capture your commits or file contents. Read the file before you send it, since paths and environment values can reveal local names that you may prefer to keep private.

## Output location and naming

By default the report is written to the current directory with a filename that includes a timestamp. The `-o` or `--output-directory` option chooses another destination, which is convenient when you are working from a directory you do not want to clutter. The `-s` or `--suffix` option controls the timestamp portion of the name, and it takes a strftime format. `--no-suffix` drops the timestamp entirely, which produces a predictable name that scripts can find.

```sh
git bugreport -o /tmp/reports -s %Y-%m-%d
```

The command above writes a dated file into a scratch directory, a pattern that keeps repeated captures from overwriting one another during an investigation.

## Diagnostics archive

The `--diagnose` option adds a zip archive with more detailed material. Its argument selects the depth of collection, and the default is `stats`. Heavier modes gather more information about the repository's object store, which is useful when the problem involves performance or corruption. The archive can be large, so check its size before uploading it anywhere.

## When to use it

Run the command whenever you are filing a report against Git itself, or when a colleague's problem seems to depend on their setup. Attaching the output early saves a round trip, because the most common first questions concern the version and platform, and those are already in the file.

It is not a substitute for a minimal reproduction. Pair the report with the exact commands that failed and the output they produced. The report says what the environment looked like, and the reproduction says what happened in it.

## Keeping captures organized

When several captures are made during one investigation, a dated suffix and a dedicated output directory keep them in order. Record which commit or configuration change preceded each capture, since a report shows only the state at the moment it was taken. Because the report is plain text, a diff between two captures highlights what changed, which is often the quickest route to the cause of a regression.

## Mistakes to avoid

Do not assume the report is anonymous. It reflects the machine it ran on, including directory structure and configured identities, so trim what you do not want to share.

Do not run it in a repository whose path contains secrets or client names without checking the output. Filenames in the report follow your local layout.

Do not rely on an old report after upgrading. Its version information is a snapshot, and a fresh capture is needed once the installed build changes.

Do not forget the suffix option when automating captures. The default timestamp changes on every run, so a script that expects one fixed filename will miss it.
