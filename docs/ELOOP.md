# ELOOP: too many levels of symbolic links (errno 62)

ELOOP is what path lookup returns when it follows symbolic links past the kernel's limit, or when a link points back into its own chain, so the path can never resolve to a real file.

## Values

BSD-family numbering uses 62, with the message "Too many levels of symbolic links". Linux uses 40 under the same symbolic name, which is one of the larger differences between the two numbering schemes. Refer to the constant in code and let the header supply the value.

## Where it comes from

Any call that resolves a path can return it: open, stat, chdir, and the calls that create entries under a path. A loop, such as a link that points to itself or two links that point at each other, triggers it at once. Long chains of ordinary links can trigger it too, because the kernel stops after a fixed number of hops. The limit applies per lookup, so the failure depends on the path being resolved, not on the process that resolves it.

## Following the chain by hand

Shell tools expose the loop without any code. The script below prints each link and its target, follows relative targets from the right directory, and stops after 40 hops, which is well past any sane chain.

```sh
#!/bin/sh
# Show the link chain for one path. A cycle would loop forever, so stop after 40 hops.
p="$1"
hops=0
while [ -L "$p" ] && [ "$hops" -lt 40 ]; do
    t=$(readlink "$p")
    printf '%s -> %s\n' "$p" "$t"
    case "$t" in
        /*) p="$t" ;;
        *)  p="$(dirname "$p")/$t" ;;
    esac
    hops=$((hops + 1))
done
[ "$hops" -ge 40 ] && echo "gave up: likely a cycle"
exit 0
```

Each line of output is one hop. A chain that ends at a regular file or a missing name is an ordinary dangling link. A chain that repeats a path it has already printed is the cycle.

## Refusing to follow a final link

When a program must not follow a link at the final component, it can open the path with O_NOFOLLOW. The call then fails with ELOOP if the last component is a symbolic link. That is the cleanest use of the error as a signal, for example when a service writes into a directory that someone else could have pointed at a sensitive file. Intermediate components are still followed, so pair the flag with checks on each directory you trust.

## Fixing the tree

Delete or repoint the links that form the cycle, then run the script again to confirm that the chain ends at a real file or at nothing. The kernel limit is fixed, so the only real repair is to break the cycle. Raising any setting or retrying the same call will keep failing until the tree changes.


The lookup limit exists so that a cycle cannot keep a system call busy forever. Without it, a self-referencing link would hold the calling thread indefinitely. Failing with ELOOP turns that hang into an immediate, reportable error, and the caller can decide whether the path is worth another try.

## Links in generated trees

Build trees and dependency directories are the usual place for accidental cycles. A tool that symlinks a directory into a subdirectory of itself creates a loop the moment the link points at an ancestor. Running `ln -s . loop` in a scratch directory reproduces the simplest case, and `ls -l loop` shows that it points at its own parent. When a generated tree fails with this error, look for a link whose target is an ancestor of the link itself, since that is almost always the one to remove.
 Keep the script in the repository next to the tree it inspects, so the next person can run it without rewriting it.
