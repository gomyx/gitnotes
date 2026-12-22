# git fsmonitor--daemon: a background daemon that tracks filesystem changes

`git fsmonitor--daemon` is an internal helper that runs in the background and records which files have changed, so that commands such as `git status` can skip scanning the whole working tree on every invocation.

## Why it exists

Finding modified files normally means comparing each tracked file's metadata with the index. In large repositories that scan dominates the time for status and diff commands. A file system monitor can instead report changes as they happen, and Git asks the monitor for the list of changed paths. The daemon is Git's built-in monitor, and the `core.fsmonitor` setting tells the main program to consult it.

The daemon is a service for one repository at a time. It watches the work tree of the repository it was started for and keeps a record that the client commands read. Because the daemon is a helper, the subcommand name carries a double hyphen and is not usually typed as a regular command.

## Starting, checking, and stopping

The `start` subcommand launches the daemon for the current repository in the background. The `status` subcommand reports whether a daemon is running and for which work tree, which is the first thing to check when performance is unexpectedly poor. The `stop` subcommand shuts the daemon down cleanly, and the `run` subcommand runs it in the foreground, which is mainly useful for debugging because its output stays on the terminal.

Enabling the feature is a configuration matter. Setting `core.fsmonitor` to true asks Git to use the built-in daemon, while setting it to a path asks Git to run an external monitor program instead. The `core.untrackedCache` setting is often enabled alongside it, since the two features cooperate to avoid rescanning directories that have not changed.

## Worked example

```
$ git config core.fsmonitor true
$ git config core.untrackedCache true
$ git fsmonitor--daemon start
$ git fsmonitor--daemon status
```

The first two lines turn on the monitor and the untracked-file cache for the current repository. The `start` line launches the background process, and `status` confirms that it is running. From then on, `git status` consults the daemon for changed paths. Timing a status call before and after the change is the simplest way to see whether the monitor helps a particular repository.

If you no longer want the monitor, stop it with `git fsmonitor--daemon stop` and remove the configuration lines. Git continues to work without the daemon, just more slowly on large trees.

## Scope of the setting

The monitor setting belongs in each repository's own configuration rather than in a template copied to every checkout. That way each work tree decides whether a daemon runs for it, and a repository that sits on an unreliable mount can keep the default behaviour while others use the daemon. Commands that rely on the monitor still produce the same results as a full scan, so switching it on or off changes speed, not the answer.

## Mistakes to avoid

Starting the daemon in the wrong directory is easy to do, because it applies to a single work tree. Run `status` from the repository you care about to confirm the association.

Expecting the monitor to see changes made while it is stopped is a mistake. When the daemon starts again, it may need to rebuild its record, and the first status call after a restart can be slower than usual.

Do not assume the monitor fixes slow network filesystems. Its benefit depends on the platform's change notifications, and on some network mounts those notifications are unreliable or absent.

Finally, avoid pointing the setting at an external monitor you have not checked. A monitor that reports incomplete changes can make Git skip files that really changed, so verify its output against a full scan before trusting it in automation.
