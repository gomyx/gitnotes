# Sending commits with git push

`git push` uploads local commits and branch pointers to a remote, and its effect depends heavily on the arguments you supply, so it pays to know exactly which remote refs each form will update.

## Refspecs in plain terms

A push names a source and a destination, separated by a colon, and git sends the objects needed to make the destination match the source. Writing `main:main` pushes the local branch to the branch of the same name on the remote. Writing `main:release` creates or moves a remote branch called release from your local main. Omitting the colon uses the same name on both sides. Git refuses to move a remote branch backwards unless you force the operation, because a backwards move would discard commits that other people may already have fetched.

When no refspec is given, git follows the `push.default` setting, which decides which branches are considered. Its default, `simple`, pushes the current branch to the remote branch of the same name, and it refuses when the upstream name differs, which guards against sending work to an unexpected place.

## Flags you will use

`-u` or `--set-upstream` records the remote branch as the upstream of the local one, so that later commands such as `git status` and `git pull` know where to look. `-n` or `--dry-run` reports what would be sent without sending it, which is worth doing before any push that touches a shared branch. `--tags` pushes local tags, and `-d` or `--delete` removes a named branch from the remote.

`--force` overwrites the remote branch whatever it currently holds, which is the dangerous option. `--force-with-lease` is the safer alternative: it overwrites only when the remote branch still points where your remote-tracking copy says it does, so it refuses if someone else has pushed in the meantime.

## Worked example

A typical sequence publishes a new feature branch, previews a push to main, and then updates a branch that you rewrote locally:

```shell
git push -u origin feature/parser
git push --dry-run origin main
git push --force-with-lease origin feature/parser
```

The first line creates the remote branch and sets its upstream in one step. The second shows what would move without changing anything. The third is the usual way to publish a rebased branch, because it protects against overwriting a colleague's commit that landed after your last fetch.

## Force pushing safely

Force pushing is appropriate on a branch that only you use, after you have rebased it and before anyone else has built on the old tip. It is inappropriate on shared branches, and it should never be used on a protected branch. Even with `--force-with-lease`, the check only compares against your local copy of the remote branch, so fetch before you force push if you have been away for a while. A quick `git fetch origin` followed by `git log --oneline HEAD..origin/feature/parser` shows whether anything has arrived that you would otherwise erase.

Pushing tags deserves its own care. `git push --tags` sends every local tag, including ones created by mistake, and it never removes a tag you have since deleted locally. To publish a single tag, name it directly, as in `git push origin v2.4.0`. Deleting a remote tag requires `--delete` together with the tag name, which is easy to confuse with deleting a branch, so read the command back before running it.

A server can also reject a push for reasons unrelated to the command's arguments. A rejection that mentions a pre-receive policy means the server refused the content or the ref name, and retrying with a force option will not help. Read the server's message, correct the cause, and push again. The client output lists each rejected ref with its reason, so scan it rather than assuming the whole push failed.
