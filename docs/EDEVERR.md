# EDEVERR: the device reported a fault while doing the work

EDEVERR is the errno value for a generic failure reported by a device driver when the hardware accepted a request but could not complete it correctly.

## Value and name

On macOS the constant is 83 and the description reads "Device error". On x86-64 Linux the number 83 is ELIBEXEC, which concerns a library that cannot be executed directly, and glibc does not define EDEVERR. The name therefore carries no meaning outside macOS, and a portable program should look it up through a guard rather than hard-code 83.

## How it differs from a missing device

EDEVERR assumes the device is present and powered. The driver tried, the hardware responded, and the result was bad. That separates it from the power-off case, where nothing answers, and from a not-found case, where the device is absent. A fault can come from a failing disk sector, a cable that drops packets, a controller that resets, or firmware that rejects a command. The errno itself is deliberately vague, so the real evidence sits in the system log.

## Finding the underlying message

The driver's detailed complaint is usually written to the unified log, and that record is the place to start. The log command below pulls the last few minutes of kernel-level messages that mention a device, which narrows the search to the period when the failure happened:

```sh
#!/bin/sh
log show --last 10m --predicate 'eventMessage CONTAINS[c] "error"' \
  --style compact | tail -n 40
```

On Linux the equivalent source is the kernel ring buffer, read with dmesg, so the same investigation applies with a different command.

## Handling it in Python

Compare the errno attribute of the OSError you catch with getattr(errno, "EDEVERR", None). The value is absent on platforms that do not define it, so check for None first. Keep the handler narrow: log the path or device name, the operation that failed, and the errno, then raise. Retrying a write to a faulty device can corrupt data further, so a retry should only be made for reads and only once.

## Handling it in C

In C, use an #ifdef EDEVERR block around the comparison. When the value matches, print the device name and call fsync() or the equivalent on any open handles before closing them, so that data already buffered is not left half-written. Then return an error to the caller.

## What to tell a user

Say that the device reported a hardware-level failure and point them to the system log. Do not suggest a reformat or a repair without evidence, since a failing drive is best copied off first. Record the time of the failure, because log entries are easier to match against the time than against the program's own output.

## Separating media from controller

A fault can sit on the storage media or in the controller that talks to it. Media faults tend to repeat at particular block addresses, while controller faults tend to affect every operation in a window of time. The unified log timestamps help with the second pattern, and a block-level read that fails at the same offset each time points at the first. Where a health-reporting tool is installed, its counters for reallocated or pending sectors give a more direct answer than the errno alone.

## Avoiding further damage

After a device fault, keep writes to a minimum. Continuing to write to a failing device can spread the damage to healthy blocks, and it can overwrite the only good copy of data. Reads of the most important files, copied to a different device, are the safer next step. A program that detects this error should stop accepting new writes to the device and finish the current transaction in a way that leaves the previous state intact.
