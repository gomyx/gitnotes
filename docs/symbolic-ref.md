# git symbolic-ref

symbolic-ref reads or writes a symbolic reference, which is a ref that holds the name of another ref rather than an object id. HEAD is the most common example.

## Symbolic and direct refs

A direct ref stores a commit id. A symbolic ref stores the text ref: followed by a target name, so following it takes one extra lookup. HEAD is normally symbolic, pointing at refs/heads/main or another branch. When HEAD holds a commit id directly, the repository is in detached state. Other symbolic refs exist too, such as refs/remotes/origin/HEAD, which records the default branch of a remote.

symbolic-ref touches only the symbolic layer. It reports or changes where the name points and leaves the working tree and index alone, so it does not behave like a checkout.

## Reading a target

Run the command with one argument to print the full name the ref points to. --short trims the output to the branch name, which most scripts want. Without it the output is refs/heads/main; with it, main. If the named ref is not symbolic, the command fails with a nonzero exit status. -q suppresses the message so the exit code alone can be tested.

--no-recurse stops after one level of indirection. Use it when a symbolic ref points at another symbolic ref and you want the immediate target rather than the final one.

## Remote default branch

refs/remotes/origin/HEAD is a symbolic ref that records the default branch of a remote. Clone creates it, and git remote set-head can refresh it. Reading it with symbolic-ref --short tells a script which branch a fresh clone would check out, which is more reliable than assuming the name main.

## Reading and repointing

A script can ask which branch the current checkout is on, and fall back to a label when HEAD is detached:

```sh
branch=$(git symbolic-ref --short -q HEAD) || branch="(detached)"
echo "on: $branch"
```

With two arguments the command makes the first name point symbolically at the second. -m attaches a message to the reflog entry, which is worth doing when a tool makes the change so the history explains itself. --delete removes a symbolic ref without touching whatever it pointed to.

## Risks of writing the link

Pointing a symbolic ref at a branch that does not exist creates an unborn branch. The next commit creates it, but many commands complain until then, and the working tree still reflects the old commit. To start a history with no parents, use git switch --orphan, which also clears the index correctly.

Writing HEAD this way bypasses the checks switch performs, such as refusing to overwrite local edits. Files can be left out of step with the new target, and git status will show them as changed relative to it.

Scripts that parse the long output tie themselves to the refs/heads/ prefix. Use --short when only the branch name matters, and keep the full form for logic that must tell branches apart from tags or remote refs.

## Symbolic refs in a fresh clone

A fresh clone records refs/remotes/origin/HEAD, and a new repository points HEAD at the initial branch name selected by configuration. Inspecting these refs with symbolic-ref explains a surprising default quickly, because the answer lives in one symbolic value rather than in a list of branches.

## Diagnosing a detached HEAD

When a symbolic lookup of HEAD fails, the usual cause is a detached HEAD, which stores a commit id instead of a ref name. Check it with rev-parse --abbrev-ref HEAD, which prints HEAD in that state, then choose between creating a branch at the current commit and returning to a branch.
