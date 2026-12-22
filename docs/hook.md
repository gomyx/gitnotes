# git hook

git hook run executes the hook scripts a repository has configured for a named event, which lets you trigger a hook by hand or from another script instead of waiting for git to fire it.

## Where the command came from

The hook subcommand was added in git 2.36. Before it existed, the only way to run a hook was to call its script directly by its path, which skipped the lookup rules git uses. The subcommand resolves a hook name the same way git does during normal operations, so it finds the script in the configured hooks directory, or in the default .git/hooks location when no directory has been configured.

## Usage

The synopsis reads git hook run followed by optional switches and the hook name. Two options shape the call:

- --ignore-missing makes a hook that does not exist count as success. Without it, a missing hook is reported as a failure, which is the right behavior when a script depends on that hook being present.
- --to-stdin=<path> feeds the contents of a file to the hook's standard input. Hooks that read a list of references, such as the ones git runs during a push, expect their input this way.

Anything after a double dash is passed through as arguments to the hook script itself.

## Example

The following line runs the pre-commit hook, tolerating its absence in repositories that do not use one:

```
git hook run --ignore-missing pre-commit
```

Because the command exits with the hook's own status, a wrapper script can branch on the result. A non-zero exit means the hook rejected the situation or failed to run.

## Pitfalls

A script that is not marked executable will not run. git hook run does not fix permissions for you, so a hook copied in from elsewhere may appear to be missing in the sense that it refuses to execute. Check the file mode with ls -l before assuming the lookup failed.

Running the hook by hand can behave differently from running it during a real commit. Git sets several environment variables before invoking hooks during its own operations, and a manual call does not reproduce all of them. A hook that depends on those variables may pass when run here and fail later, or the reverse.

Be careful with --to-stdin when the hook does not read standard input. The file is still opened and fed, so the mistake shows up only as an unused input, not as an error. Hooks that never read stdin should not be given the option.

## Standard hook names

Git recognizes a fixed set of hook names tied to particular operations. Examples include pre-commit, which runs before a commit is created; commit-msg, which receives the path to the message file; pre-push, which runs before a push is transmitted; and post-checkout, which runs after a checkout completes. The hook run subcommand accepts these same names, so one command can exercise any of them by hand.

## Where to look when it fails

When a hook behaves unexpectedly, start by confirming which path git resolved. A custom hooks directory set through the core.hooksPath setting overrides the default location, so a script placed in .git/hooks will be silently ignored when that setting points elsewhere. Checking the configuration first avoids editing the wrong copy of the script.

Finally, keep hook scripts short and deterministic. They run during ordinary work, and a slow or interactive hook will stall the operation that triggered it. Moving heavy checks into a separate command that you call explicitly often serves a team better than making every commit wait.
