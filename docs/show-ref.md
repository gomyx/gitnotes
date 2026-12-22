# git show-ref

show-ref lists the references stored in a repository, pairing each full ref name with the object id it currently points to, and can also test whether one specific ref exists.

## Listing mode

With no arguments, show-ref prints every reference under refs/, including branches, tags, and remote-tracking refs. Each line is an object id, a space, and the full name. The --head option adds HEAD to the top of the list, so one command shows where everything points.

--branches limits the listing to refs/heads and --tags limits it to refs/tags; you can combine the two. -d (--dereference) adds an extra line for each annotated tag that peels to a commit, ending in ^{}, so you can see the commit a tag ultimately names.

Patterns given after the options match the tail of each ref name. A pattern of main matches refs/heads/main and also refs/remotes/origin/main, so the output can contain several names for the same word.

## Verify mode

--verify switches the command into a single-reference check. You name one fully qualified ref, such as refs/heads/main, and show-ref prints its object id only if the ref exists. The name is not matched loosely in this mode, which makes it the safer choice in a script. Add -q (--quiet) to suppress output and rely on the exit status alone.

The exit status is zero when the ref exists and nonzero when it does not, so a shell conditional can branch on the result without parsing any text.

## Peeled tags in practice

An annotated tag points at a tag object, and -d appends a second line naming the commit underneath, marked with ^{}. A script that needs the commit behind a release should read the peeled line, because the plain line gives the tag object's id. Lightweight tags have no peeled line at all, so a script that handles both kinds must check for the suffix before reading it.

## Scripts that test for refs

A release script can check for an existing tag before creating another, printing nothing on success:

```sh
if git show-ref --verify --quiet refs/tags/v2.3.0; then
  echo "v2.3.0 already exists"
fi
```

The snippet is safe to run repeatedly because it only reads.

## Why patterns surprise people

Loose matching is the usual trap. A short name in listing mode can match several refs, and people often act on the first line. Use --verify with the full ref path whenever the result drives an action.

show-ref reports the object a ref points to at the moment you run it, and it does not resolve symbolic refs such as HEAD unless --head is given. A ref updated by another process may briefly show its old value.

For a commit id to use in a revision expression such as main~2, use git rev-parse instead, since show-ref does not understand ancestry syntax.

## Abbreviated and hash-only output

--hash prints only object ids, which helps a script compare values without parsing names. --abbrev shortens those ids, and the default length depends on repository settings, so a script that needs a fixed width should pass --abbrev with an explicit value. Abbreviated ids are for display only; comparisons should use the full form.

## Refs outside branches and tags

Remote-tracking refs, the stash ref, and namespaces created by other tools all appear in the unfiltered listing. A filter on --branches or --tags does not reveal them, so a cleanup script that acts on everything it lists should narrow its pattern first. The listing is sorted by name, which makes two listings from different repositories easy to diff.
