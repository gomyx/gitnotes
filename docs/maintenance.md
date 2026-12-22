# git maintenance: recurring housekeeping for repositories

git maintenance is the built-in subcommand that runs repository housekeeping on a schedule or on demand, covering repacking, commit-graph refreshes, and ref cleanup, so that routine upkeep stops depending on someone remembering to run git gc.

## Tasks it can run

Each housekeeping job is a named task. The gc task performs the same cleanup as the standalone gc command. The commit-graph task rewrites the commit-graph file that speeds up history walks. The prefetch task fetches from every configured remote but writes the results under refs/prefetch/, so your local branches stay exactly where they were and a later fetch has less to download. The loose-objects task packs loose objects into a pack, and incremental-repack merges small packs without rewriting the whole set. The pack-refs task moves loose refs into the packed-refs file.

## Registering a repository

Registration records which repositories the scheduler should visit. The register subcommand adds the current repository to the global list of maintained repositories, and unregister removes it again. Registering changes nothing else by itself. The start subcommand installs a scheduler using whatever native job facility the operating system offers, and stop removes it. If you delete a repository, unregister it first, otherwise the scheduled runs keep visiting a path that no longer exists and report failures.

Registration is stored in global configuration rather than inside the repository, so a second clone on the same machine is not picked up automatically. Each clone you want maintained needs its own register call run from inside that clone.

## Running tasks by hand

The run subcommand executes tasks immediately. When you pass no --task option, it runs the tasks that are enabled in configuration under maintenance.<task>.enabled. Passing --task selects one or more tasks and runs them in the order given. The --auto flag asks each task whether it is actually needed, using the same thresholds the automatic path applies, so it can run from a shell hook or login script without surprises.

```sh
git maintenance register
git maintenance run --task=prefetch
git maintenance run --task=commit-graph --quiet
git config --get-all maintenance.repo
```

## Scheduling frequency

Each task can carry a schedule key under maintenance.<task>.schedule, set to hourly, daily, or weekly. The scheduler calls run with the matching frequency, so a light task such as prefetch can run often while a heavier one such as gc runs rarely. Keeping the heavy tasks infrequent matters most on machines that also serve other work, because a repack can take a long time and a lot of disk I/O.

Scheduled runs are separate from the commands you type, so a repository can be busy when a repack begins. The automatic gc trigger controlled by gc.auto still fires after ordinary commands, which means both mechanisms can act on the same repository. Read the current threshold with git config --get gc.auto before deciding whether a schedule is needed at all.

## Mistakes to avoid

- Expecting start to choose tasks. It only installs the scheduler; the task list comes from configuration.
- Reading prefetch as an update of your branches. It writes only refs/prefetch/, so git status and your branch heads do not change until you merge or fast-forward yourself.
- Deleting a repository without unregistering it, which leaves the scheduler pointing at a missing path.
- Scheduling gc at high frequency on a repository that has many concurrent writers, where the repack competes with pushes.
- Treating maintenance as a replacement for backups. It reorganizes objects and refs; it does not copy them anywhere.
