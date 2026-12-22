# E2BIG: Argument list too long

E2BIG is errno value 7, returned by the exec family when the combined size of the argument strings and environment strings passed to a new program exceeds the system's allowed limit.

## Where the limit comes from

When a program starts another program, the kernel copies the argument vector and the environment into the new process's initial memory. That copy has a fixed ceiling, usually reported by a constant named ARG_MAX, and the ceiling covers the sum of all the strings, plus bookkeeping for each pointer. Exceeding it fails the exec call before the new program runs at all, so no partial work happens. The limit is a property of the system configuration rather than of any single argument, which means a program can fail with this error even when each individual argument is short.

## Checking the limit

The value can be read from the shell with getconf. The script below reports the limit and the space the current environment already consumes, which is often the surprise, since a large environment leaves less room for arguments.

```sh
#!/bin/sh
limit=$(getconf ARG_MAX)
echo "exec limit: $limit bytes"
echo "environment: $(env | wc -c) bytes, including newlines"
```

The environment figure is an approximation, because the kernel counts each variable as name, equals sign, value, and terminator. The number is still useful for seeing whether the environment is the part that needs trimming.

## Typical triggers

The most familiar case is a shell glob that expands to thousands of file names, which the shell then passes to a single command. Another is a program that builds a single very long argument from a file, for example by joining every line of a list. Both produce this error even though the file system and the command itself are healthy. Moving the bulk of the data out of the argument list is the lasting fix.

## Workarounds

Several approaches avoid the limit entirely. The xargs utility splits a long list into several invocations that each fit under the ceiling. Find can run a command with many matches collected into batches. A program that accepts input on standard input or from a file can receive the list without it ever appearing in the argument vector. Each of these keeps the work intact while staying below the kernel's copy limit.

## Handling it in a program

A launcher that starts children should check the result of the exec call and report this value with the size of what it tried to pass, so that the failure is explained rather than mysterious. Splitting a batch and retrying with smaller pieces is a reasonable automatic response, provided the program tracks which items were already processed so nothing runs twice.

Tests for this path are cheap to write. A test can generate an argument list just past the limit, confirm that the launcher reports the failure with a useful size figure, and then verify that the batching logic runs every item exactly once. Using a marker file per item, rather than parsing output text, makes the check reliable across environments where the limit differs.

Shell pipelines that generate command lines from directory listings can avoid the problem by building the list one line at a time. Feeding names through a loop, or through xargs with a sensible batch size, keeps each invocation small without changing what the command does.

Measuring the largest batch a given system accepts is a quick calibration step. Running the launcher with growing sizes until the failure appears, then choosing a batch comfortably below that point, leaves a margin for environment changes that add variables.
