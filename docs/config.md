# git config: reading and writing settings at each scope

Git config stores key and value pairs that control how git behaves, and it can read or change them at the system, global, local, worktree, or an explicitly named file scope.

## Scopes and precedence

The system scope applies to every user on the machine and usually lives in a file under the installation prefix. The global scope applies to one user account, and its usual location is a file in the home directory. The local scope belongs to a single repository and is stored in its git directory. The worktree scope applies to one linked working tree when the worktree extension is enabled. When the same key appears at several levels, the most specific one wins, so local overrides global and global overrides system. A one-off value passed with `-c` on the command line beats all of them for a single invocation.

## Reading values

The `--get` option prints the value of a key, and `--get-all` prints every value of a key that appears more than once. The `--list` option, short form `-l`, prints everything that git can see at the current location, and `--show-origin` adds the file that each setting came from. That last flag is the fastest way to answer why a setting has an unexpected value, because it reveals which file wins. The `--null` option separates entries with a zero byte, which is safer than newlines when a value may contain them.

## Writing and removing values

Setting a key without a scope flag writes to the local file when you are inside a repository, and otherwise to the global file. The `--global`, `--system`, `--local`, and `--worktree` flags select a scope explicitly, and `--file` takes a path for a configuration file that is not part of the standard layout. The `--add` option appends a value without replacing an existing one, while `--replace-all` rewrites every occurrence of a key with the new value. The `--unset` option removes one value and `--unset-all` removes every value, and both exit with an error if the key is absent. The `--edit` option opens the chosen file in your editor, which is useful when you want to see the whole section at once.

```sh
git config --show-origin --get-all remote.origin.fetch
git config --global core.autocrlf input
git config --unset-all --local remote.origin.fetch
```

## Typed values and quoting

The `--type` option asks git to normalise a value as a boolean, an integer, or a path, which means `yes`, `on`, and `1` all come back as true when the boolean type is requested. Without a type, git stores exactly what you typed. Values with spaces need quotes on the command line so the shell does not split them, and a value that starts or ends with spaces must be quoted inside the file as well, since trailing whitespace is otherwise dropped.

## Multi-valued keys

Some keys, such as the fetch refspecs of a remote, accept several values by design. Running a plain set command on such a key replaces only the value you name if you also give it an old value as a pattern, so be deliberate about which occurrence you change. Forgetting this and running an unset with the wrong pattern is a common way to break a remote's fetch configuration without noticing, so list the values first with `--get-all` and confirm the one you intend to modify.

## Pitfalls worth remembering

Keys are case-insensitive in their section and name parts, but the subsection between quotes is case-sensitive, and this distinction surprises people who copy keys from different sources. Editing a file by hand is also fine, but git will reformat sections the next time it writes to them. Finally, a global setting for a name or an email address will apply to every repository on the machine, so check the local scope before committing somewhere that requires a different identity.
