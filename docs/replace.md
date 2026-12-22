# git replace: swapping one object for another without rewriting history
git replace records a mapping that makes Git read one object in place of another, storing the mapping under refs/replace/ so the substitution is visible to every command that reads that object.
Because the original objects are untouched, a replacement can repair a bad commit message or graft a missing parent into view without changing any hash. The sections below explain where mappings live, how to list and remove them, how to share them, and where they break down.

## Where mappings live
Each replacement is a reference named after the original object's full identifier, under the refs/replace/ namespace. Creating one adds a ref; deleting it removes the substitution. Because they are refs, they can be listed, packed and inspected like branches, which also means they are easy to forget.

Replacement applies to nearly every command that reads objects, including log, show, diff and blame. It does not change the stored history, so the original hashes remain valid and signatures on the originals still verify.

## Creating, listing and removing
The basic form maps one object to another. Listing shows the originals that have replacements. Deleting restores the normal view.

## Worked example
Suppose a commit carries a wrong message and a corrected copy has been made with the same tree. Map the bad commit to the fixed one, check the effect, then remove the mapping when it is no longer wanted:

```sh
git replace 4c0d7e1 9b2f30a
git log --oneline -1 4c0d7e1
git replace --list
git replace -d 4c0d7e1
```

The log line shows the replacement's content while the original object stays in the database. Deleting the reference returns the view to the original.

## Editing and grafting
The --edit option opens a copy of the original's content in an editor and records the result as the replacement, which is convenient for correcting a message. The --graft option changes a commit's parents, which can reconnect history that was cut apart. Use graft only when you understand the parent list you are producing, because a wrong graft makes history look as if it never happened.

## Sharing and disabling
Replacement refs are not fetched or pushed by default. To share them, push the namespace explicitly, for example with a refspec from refs/replace/* to the same name on the remote. Collaborators then have to fetch that namespace themselves to see the substitution.

To ignore replacements for one command, set GIT_NO_REPLACE_OBJECTS to 1. Useful when comparing a replaced view against the original history.

## Mistakes to avoid
- Assuming a replacement rewrites the repository for others. It does not, unless they fetch the replace namespace.
- Using replacement to fix a signed commit and then expecting the signature to verify on the replacement. Verification uses the object actually stored.
- Creating a chain of replacements that points back into itself, which makes the displayed history confusing.
- Forgetting that a replacement can outlive the work it was meant for. Check --list periodically and delete mappings that are no longer needed.
- Relying on replacement for security review. Anyone with access can add one, so a log that looks clean may not reflect what was originally committed.

Before sharing a replacement, verify the view with GIT_NO_REPLACE_OBJECTS=1 set, then again without it, so you know exactly what changed.
