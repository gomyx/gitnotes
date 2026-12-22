# git difftool--helper: the internal wrapper that launches a comparison tool

`git difftool--helper` is an internal helper that `git difftool` uses to start a configured comparison program for one pair of files, and it is not meant to be typed by people in everyday use.

## Where it fits

When you run `git difftool`, the front-end command works out which files differ and which program should show them. For each file it then needs to hand two paths, one for the old content and one for the new, to a program that knows how to display them. The helper is the piece that does that handoff. It keeps the logic for locating the configured tool, honouring the prompt settings, and cleaning up temporary copies in one place, so the front-end command can stay focused on selecting files.

Because the helper is internal, its exact behaviour can change between Git releases. Scripts should call the public `git difftool` command rather than reaching into the helper, since the public interface is the one with stable options and documented configuration keys.

## What it receives

The helper is invoked with two file paths that point at the content to compare. In the usual flow, one path refers to a temporary file holding the old version of an entry and the other refers to the current version, either in the working tree or in a temporary copy. The front-end sets environment information that tells the helper which tool to run and whether the session should be a graphical one.

Those environment details are an implementation matter. The important practical point is that the helper expects two paths and does not perform any selection of its own, so passing it arbitrary arguments produces a comparison of whatever files you name.

## Practical use

Most people never need to invoke the helper directly. The one time it is useful to know about is when you are debugging why a particular tool does not start. The configured command for each tool lives under `difftool.<name>.cmd`, and checking that value against what the helper would run is a sensible first step.

A quick way to verify a tool outside Git is to run it yourself on two known files, then compare its behaviour with the helper's invocation. If the external tool works from the shell but not from Git, the difference is almost always in the configured command string or in how the tool expects its arguments.

```
$ git config --get difftool.meld.cmd
meld "$LOCAL" "$REMOTE"
```

The variables named in the configured command are filled in by the front-end before it runs the tool. Keeping the quoting intact matters, because a missing pair of quotes around a path with spaces will break the launch.

## Mistakes to avoid

Calling the helper by hand with guessed arguments is the most common error. It will run, but it will not have the environment the front-end normally supplies, so the result can be a tool that opens with no files or with the wrong ones.

Editing the helper's behaviour through its internal name is also unwise. Configuration belongs in `difftool.<name>.cmd`, `diff.tool`, and related keys, which are documented and stable.

Be careful with temporary files. The helper and its front-end create copies so that tools can read stable content, and removing those copies manually while a session is running can confuse the tool.

Finally, if a tool fails to start, check the public settings before blaming the helper. In practice the cause is nearly always a missing tool on the path or a mistyped name, and `git difftool --tool-help` will show which names Git can actually use.
