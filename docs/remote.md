# Naming and managing remotes

A remote is a short name that git stores in the repository configuration and maps to a URL, and `git remote` is the command for adding, renaming, inspecting, and pruning those names.

## What a remote entry holds

Each remote occupies a section in `.git/config` with two central settings. The `url` key says where objects are fetched from and, unless a separate push URL is present, where they are sent. The `fetch` key is a refspec that maps branch names on the remote to remote-tracking names locally, which is what lets `git fetch` update `refs/remotes/origin/*` without touching your own branches. Running `git remote -v` prints the fetch and push URLs for every remote, and that output is the first thing to check when a push goes to an unexpected place.

Remote names are arbitrary. `origin` is only a convention chosen by the tool that clones a repository, and nothing special happens to a remote called origin apart from that default in commands that omit a name.

## Subcommands

The subcommands you will use most are `add`, `rename`, `remove`, `set-url`, `get-url`, `show`, and `prune`. `add` creates a new entry together with its fetch refspec. `rename` changes the name and rewrites the matching remote-tracking refs and refspecs so they stay consistent. `remove` deletes the entry along with its remote-tracking refs, though it leaves your local branches alone. `set-url` changes the address, and adding `--push` restricts the change to the URL used for pushing, which lets you fetch from one place and publish to another.

`git remote show <name>` contacts the remote and summarises its branches, including which local branches track which remote ones and which of them are out of date. That network call makes it slower than `git remote -v`, but it reveals far more.

## Worked example

Adding a second remote for a mirror, sending pushes to a separate backup address, and then checking the result:

```shell
git remote add mirror git@mirror.example.internal:team/parser.git
git remote set-url --push mirror ssh://backup.example.internal/parser.git
git remote show mirror
```

After this, fetches from `mirror` come from the first address, while pushes to it go to the backup. The `show` output confirms both the fetch URL and the push URL, so a mistyped host is visible before anything is sent.

## Pruning stale branches

When a branch is deleted on a remote, your remote-tracking copy lingers until something removes it. `git remote prune <name>` deletes those stale names for one remote, and `--dry-run` lists them without deleting anything. Pruning touches only remote-tracking refs, so the local branches that once tracked them keep their commits and simply lose the upstream link. Run the dry form first, since the list can be longer than you expect on a repository that has been fetched for years.

A frequent mistake is to use `git remote remove` when you meant to change the address. Removing an entry discards its refspec, and recreating it by hand is easy to get wrong, so use `set-url` for that purpose and keep `remove` for remotes you genuinely no longer need.

Some remote URLs embed credentials, and `git remote -v` prints them in full. Anything that displays remote configuration can therefore expose a password, so prefer key-based or helper-based authentication. Treat any URL carrying a secret as sensitive when sharing logs or screenshots. If a secret has already landed in the configuration, rotate it and update the remote with `set-url`, rather than only deleting the line from a file that may have been copied elsewhere.
