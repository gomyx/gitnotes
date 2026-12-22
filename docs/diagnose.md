# git diagnose: collecting a report for bug reports

Git diagnose gathers facts about a repository and its environment into a single archive that can be attached to a bug report, and it reads the repository without changing any object, reference, or configuration value.

## What goes into the archive

The archive is a zip file whose name carries a timestamp, and it contains several plain-text files. They describe the object store, including counts and sizes of loose objects and packs, the state of the index and the references, and the configuration that is in effect. Because the goal is to help a maintainer reproduce a problem, the report aims to describe the shape of the repository rather than its contents. Even so, paths, remote URLs, and configuration values can appear in the output, so the contents deserve a look before the file leaves your machine.

## Choosing an output location

The `-o` option sets the directory where the archive is written. Point it at an empty directory you create for the purpose, so that the archive is easy to find and nothing else is mixed into it. The `-s` option adds a suffix to the file name, which helps when you collect several reports for different repositories on the same day. Running the command from inside the repository is required, since it describes that repository and not another one.

```sh
mkdir -p /tmp/git-report && cd ~/work/project && git diagnose -o /tmp/git-report -s incident
ls /tmp/git-report
```

## Reviewing before sharing

Open the archive and read it through before attaching it anywhere. Check the remote URLs, since a URL can carry a user name or a host that is private to your organisation. Check the configuration listing for tokens, signing key identifiers, or custom helper paths that you would rather not disclose. Removing an entry from the archive and repacking it is acceptable, provided the maintainer is told which parts were withheld, because a report with missing sections can still be useful.

## When the command fails

The command depends on the repository being readable, and an index or object database that is damaged can stop the collection partway through. In that case the archive may be missing some files, and the error output is the best clue to what failed. Running the repository integrity check separately often produces a more specific message than the report does, and that output is worth including alongside the archive. A failure caused by a missing output directory is the most common and the easiest to correct.

## Relation to other inspection commands

Several other commands report pieces of the same information. The count-objects command shows object and pack sizes, the config listing with origin information shows where each setting came from, and the status command describes the index. Diagnose is valuable because it gathers those facts at one moment, which makes a report consistent. Running the pieces individually is useful when you only need one fact, and the archive is better when a maintainer needs the full picture.

## Keeping reports useful

Generate the report close to the time the problem occurs, because repository state changes quickly during busy work. Note the git version that produced the archive, since the set of collected files depends on the release, and include the exact command you ran that triggered the problem. A short written description alongside the archive lets a maintainer decide quickly whether the report matches their question.
