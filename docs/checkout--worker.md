# The git checkout--worker helper

`git checkout--worker` is an internal helper that `git checkout` and related commands start as a separate process when they write many files at once. It is not a command people are meant to run directly, and its interface can change between releases without notice. This note explains what it does so that its appearance in a process list or a bug report makes sense.

## Why a separate process exists

Writing a large tree to disk is often limited by file system latency rather than by CPU. When a checkout touches tens of thousands of files, doing them one at a time leaves the disk idle between operations. The parallel checkout feature splits the list of files into batches and hands each batch to a worker. Workers write their files concurrently, and the main process collects their results and updates the index once everything has finished.

The helper exists so that the workers can run as their own processes, which keeps the main process responsive and lets each worker handle its own list of paths without shared state.

## Configuration

The number of workers is controlled by configuration rather than by a command-line flag. The `checkout.workers` setting caps concurrency, and a value of zero or one disables the parallel path. The setting only affects how writes are scheduled. It does not change which files are written or what their contents are, so the final tree matches a serial checkout exactly.

```sh
git config --global checkout.workers 4
```

Four is a reasonable starting value on a laptop with an SSD. Larger values help on network file systems with high latency, and they can hurt on small machines where the extra processes compete for memory.

## The visible option

The helper accepts a small set of options from its caller, and the only one of practical interest here is `--prefix`, which the parent process uses to set a directory prefix when writing files. Users who see the helper in a process list do not need to pass anything to it. Treat any direct invocation as unsupported.

## Diagnosing slow checkouts

If a checkout is slow, measure it before changing settings. The helper appears only during the write phase, so a checkout that spends most of its time elsewhere will not benefit from more workers.

Antivirus scanners and file watchers can make the write phase slow regardless of worker count. Excluding the repository directory from real-time scanning often matters more than any Git setting.

## Where the gains come from

Parallel writes help most when the target file system handles concurrent file creation well. Local solid-state disks and many network mounts do. Some sync or scanning layers serialize writes, which erases the benefit. If workers are configured and throughput does not improve, the bottleneck is probably outside Git.

## Mistakes to avoid

Do not script against the helper. Its arguments and its handshake with the parent process are internal, and a script that depends on them will break on the next upgrade.

Do not set `checkout.workers` very high in an attempt to speed up a checkout that is limited by something else. Extra workers add overhead without adding throughput past the point where the disk saturates.

Do not confuse the helper with the parallel fetch or pack settings. Those are configured separately, and tuning one does not change the others.

Do not assume every checkout uses the parallel path. Small checkouts take the serial route, so a timing change on a tiny repository says little.
