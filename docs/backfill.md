# The git backfill command

`git backfill` fetches objects that a partial clone has left out, so that operations which need them can run without a network round trip for each one. It is a recent addition, present in the installed Git 2.51, and it only has a meaningful effect in repositories created with a filter.

## The situation it addresses

A partial clone made with a blob filter, such as `--filter=blob:none`, downloads commits and trees but defers file contents. Most navigation works, yet commands that read many old file versions fetch them one at a time on demand. That is slow on high-latency links. Backfill lets you pull the missing objects in larger batches up front, trading a single longer transfer for many short ones later.

## Options

The command takes two options, confirmed by `git backfill -h` on the installed version:

- `--min-batch-size=<n>` sets the minimum number of objects requested in one round. Larger batches reduce round trips but raise the size of each response.
- `--sparse` and `--no-sparse` control scope. With `--sparse`, only objects inside the current sparse-checkout cone are considered. `--no-sparse` considers the whole history.

Check the help output on your own installation before scripting these flags, since the set of options grows between releases.

## A worked example

Clone a repository without file contents, then fill in only what a sparse checkout needs:

```sh
git clone --filter=blob:none --sparse <url>
cd service
git sparse-checkout set internal/billing
git backfill --sparse --min-batch-size=200
```

After the last step, the blobs inside the sparse cone are present locally. Files outside it remain absent, and commands that touch them will fetch on demand as they always did.

## Interaction with other tools

Backfill only moves objects that the repository already knows are missing. It does not change which commits are reachable, and it does not alter the filter recorded in the configuration. If you later want a fuller history, you still need an ordinary fetch with the filter removed, or a fresh clone.

Log and blame commands can trigger fetches of their own when they reach unfetched blobs. Running backfill beforehand keeps those fetches out of an interactive session, which is the main reason to use it.

## Measuring what is still missing

To see which objects remain absent, `git rev-list --objects --missing=print --all` prints the affected entries with a leading question mark. Running it before and after a backfill shows how much the batch actually filled in. The check is cheap compared with the transfer itself, so it is worth doing once when tuning the batch size for a particular remote.

## Mistakes to avoid

Do not run backfill on a full clone and expect a change. Without a partial-clone filter there is nothing missing, and the command has nothing to do.

Do not set the batch size to an extreme value to speed things up. Very large batches can exceed what the server is willing to send in one response, and the failure looks like a stalled transfer.

Do not assume `--sparse` matches your mental picture of the checkout. It uses the sparse-checkout definition in effect at the moment you run it, so update that definition before backfilling.

Do not treat backfill as a backup. It restores object availability only in this clone. The remote still holds the authoritative copy, and the local clone is as good as the remote connection that filled it.
