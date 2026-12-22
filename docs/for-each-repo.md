# git for-each-repo: running one Git command across a list of repositories

`git for-each-repo` runs a Git subcommand once in each repository whose path is listed in a multi-valued configuration key, which lets a single invocation apply the same operation to a set of checkouts that a user or a tool keeps track of.

## How the list is stored

The command reads the paths from a configuration key you name with `--config=<key>`. Because the key is multi-valued, each occurrence contributes one repository path. Paths are typically added with `git config --add`, which appends a value without replacing the ones already present. The command does not discover repositories on its own, so the list is the single source of truth, and adding or removing a repository means editing that key.

Internally Git uses this mechanism for its own maintenance scheduling, where the list records the repositories that background maintenance should visit. Reusing it for an ad hoc list works, but the key name you choose should be one that nothing else in your configuration already uses.

## Arguments after the options

Everything after the options is treated as the Git command and its arguments to run in each repository. A double dash can separate the two halves when the subcommand itself begins with a hyphen, which keeps the parser from mistaking a flag for one of its own options. The command runs the subcommand in each path in the order the configuration lists them, and it reports failures without stopping the loop, so one broken checkout does not hide the rest of the results.

Because each run happens in a separate process, environment changes made in one repository do not leak into the next. Each invocation behaves as if you had changed into that directory and typed the command yourself.

## Worked example

```
$ git config --global --add reposet.checkouts ~/src/api
$ git config --global --add reposet.checkouts ~/src/web
$ git for-each-repo --config=reposet.checkouts -- status --short
```

The first two commands record two checkouts under a custom key. The third runs `git status --short` in each of them and prints the results grouped by path. The key name `reposet.checkouts` is an invented example; any key you choose works the same way, provided it is multi-valued and used only for this purpose.

Read-only commands are the safest candidates for this kind of loop. Before running something that changes state, such as a fetch or a garbage collection, test the same invocation with a single repository to confirm it does what you expect.

## Keeping the list tidy

Because the list is ordinary configuration, it can be inspected and edited with the same tools as any other key. `git config --get-all` prints every recorded path, and `git config --unset-all` followed by a fresh set of `--add` calls rebuilds the list from scratch. Keeping the paths absolute avoids surprises when the command is run from a different directory, since each entry is used as given. A short review of the list every so often catches moved or deleted checkouts before they generate errors in a routine run.

## Mistakes to avoid

Expecting the command to scan the disk for repositories is a misconception. If a path is missing from the list, it will not be visited, and no warning will mention it.

Writing a path with a plain assignment instead of `--add` can overwrite or refuse to change a multi-valued key. Use `--add` when building the set, and check the result with `git config --get-all` before running anything.

Listing a path that is not a repository produces an error for that entry, and the error is easy to skim past in long output. Check the exit messages and clean up stale entries periodically.

Finally, be careful with commands that mutate history. The command applies the same operation everywhere, so a rewrite that is correct in one repository may be wrong in another with different branches or remotes. Rehearse on one checkout first.
