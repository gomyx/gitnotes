# Fetching and integrating with git pull

`git pull` runs a fetch followed by an integration step, merging or rebasing the fetched upstream history into the current branch, which makes it a convenient shortcut that quietly combines two separate decisions.

## What happens in order

The command first contacts the remote named in the branch's upstream configuration, or the one you name on the command line, and downloads any objects and ref updates it does not already have. It then integrates the newly fetched commits with your local branch. Integration either creates a merge commit, replays your local commits on top of the upstream, or fast-forwards the branch when your history is an ancestor of the remote's. The fetch always happens first, so a pull can change remote-tracking branches even when the integration step fails.

Because the two steps are separate underneath, it helps to know which one a failure belongs to. A network or authentication problem occurs during the fetch, while a conflict or a refused fast-forward occurs during integration.

## Choosing the integration mode

Flags select the strategy for a single run. `--rebase` replays local commits onto the fetched history, and `--no-rebase` forces a merge even when a configuration setting would otherwise rebase. `--ff-only` refuses to proceed unless the branch can fast-forward, which makes it a good default for people who want every divergence to be handled explicitly. `--no-ff` records a merge commit even when a fast-forward would have been possible. `--autostash` stashes uncommitted changes before the integration and restores them afterwards, which avoids the common complaint that a pull refuses to run on a dirty tree.

## Worked example

A common command for a feature branch combines a rebase with an automatic stash, and the second line confirms which mode the repository prefers:

```shell
git pull --rebase --autostash origin main
git config --get pull.rebase
```

If the configuration query prints nothing, no default has been set, and the pull will fall back to merging unless the command line says otherwise. Writing the mode into the command, as above, makes the intent visible to whoever reads your shell history or a script.

## Settings that change the default

The `pull.rebase` setting controls what happens when no flag is given. Accepted values include true, false, merges, and interactive, and the choice applies to every repository where the setting is present. `pull.ff` can be set to only, which behaves like `--ff-only` on every pull, and `pull.octopus` governs the strategy used when several branches are merged at once. Read the value you have before assuming a pull will create a merge commit, because a repository configured to rebase will rewrite your local commits without any warning in the output.

Keep the fetch and integration distinction in mind when you choose between pulling and running `git fetch` followed by a deliberate merge or rebase. The explicit sequence takes one more command, but it lets you inspect the fetched commits before anything local moves.

A pull on a branch with no upstream fails and asks you to name a remote and branch. The quickest fix is to set the upstream once with `git branch --set-upstream-to`, after which a bare pull does the right thing. `git status` reports how far the branch is ahead of or behind its upstream, which confirms the setting.

Pulls in scripts need a few precautions. Use `--ff-only` so that an unexpected divergence fails loudly rather than creating a merge commit nobody reviewed. Check for a clean tree first, because a pull that stops mid-integration leaves the repository waiting for a human decision. Logging the fetched range before integrating makes later investigation much easier.
