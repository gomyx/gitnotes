# git submodule--helper

submodule--helper is an internal program that the git submodule command calls to carry out its work, and it is not meant to be run by people or by scripts.

## Where it sits

The public submodule command is a front end. For the parts that read configuration, walk the index, or fetch objects, it hands control to this helper, which is installed in git's private execution directory rather than on your ordinary PATH. You can find it by asking git where its helper programs live, where a file named git-submodule--helper sits next to the other helpers.

Because the public command is the documented surface, it is the thing kept stable. The helper's arguments, output, and subcommands have changed between releases as the submodule code was reorganized, so anything built on top of it may break without notice.

## Why the split exists

The porcelain command has long been a shell script, which keeps the decision logic easy to read and change. Heavier work, such as reading the index and the object database, runs in compiled code. The helper is the seam between the two. Knowing this explains why its output looks like raw data, and why a wrapper change can alter which helper subcommands run.

## What it is not

It is not a supported interface. Its help text is terse and assumes a wrapper script is the caller, so a direct call often prints a usage message rather than useful output. It also skips the checks and messages the wrapper adds, which means a direct call can change repository state in a way the normal command would refuse.

The subcommand names describe internal steps of the submodule machinery. Treat any use of them in a script as a dependency on git internals.

## What to use instead

Use git submodule with its documented subcommands: status to inspect, init and update to populate a working tree, foreach to run commands across submodules, and sync to refresh configured URLs. The public interface reports errors in readable form and leaves the repository consistent when it fails.

This command shows the same information a debugging session would look for, through the supported route:

```sh
git submodule status --recursive
```

If that is not enough, inspect the .gitmodules file and the .git/modules directory, where each submodule keeps its own repository data.

## Diagnosing a misbehaving submodule

When a submodule command fails with a message that suggests an internal error, first confirm the git version you are running. The helper is installed alongside the wrapper, and a mismatch between an older wrapper and a newer install can produce strange messages. Reinstalling git restores matching files.

Check the repository state directly next. A missing object, a detached HEAD inside the submodule, or a URL that no longer resolves produces errors that look internal but have ordinary causes.

If you are writing tooling that manipulates submodules, read .gitmodules and the index with plumbing commands and invoke only the public submodule subcommands for changes. That keeps the tooling working across releases.

## Matching errors to public steps

Errors from the helper often name an internal step rather than the command you typed. Matching the failing step against the public subcommand list narrows the cause quickly, because the public subcommands map closely onto those internal steps.

## Expectations for scripts

Scripts that need submodule information should read the public status output rather than helper output. A script that must run on several git releases should restrict itself to the subcommands the public page lists, and test those calls on the oldest release it supports.
