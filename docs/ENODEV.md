# ENODEV: Operation not supported by device (errno 19)

ENODEV reports that a device node was found but the driver behind it cannot perform the requested operation, or that the device does not exist at all in the form the caller expected.

## Two different meanings

The name is misleading. On Linux it is used in two overlapping situations. The first is a call against a device file whose driver is absent, has been unloaded, or refers to hardware that has since disappeared, so the kernel has no operations table to dispatch to. The second is a filesystem or device-specific request that the driver does not implement, which the driver reports by returning ENODEV from its handler. In both cases the caller sees the same errno and must read the context to know which applies.

`mount(2)` returns ENODEV when the requested filesystem type is not compiled into the kernel or has no loaded module. This is one of the most common reasons for the error in practice: a `mount -t` command names a type the running kernel does not support. `open` on a device file can return it when the driver has not registered the minor number. Some `ioctl` requests on a device node also return it when the driver declines the control code.

On macOS the value exists with the same number and the usual meaning, though the set of drivers and their naming differs.

## Narrowing down the cause

Check whether the driver is present before blaming the call:

```sh
grep -w ext4 /proc/filesystems
lsmod | grep -i nvme
ls -l /dev/nvme0n1
```

`/proc/filesystems` lists the filesystem types the running kernel supports, so a missing entry explains a failed mount without any further investigation. `lsmod` lists loaded modules. A device node that exists but whose module is missing usually points to a hotplug event that left the node behind after the hardware was removed.

## Handling the error in C

The following helper tries to open a device and reports ENODEV in terms the operator can act on. Note that a missing driver is a configuration fault, so the function reports it rather than retrying.

```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>

int open_device(const char *node)
{
    int fd = open(node, O_RDWR);
    if (fd < 0) {
        if (errno == ENODEV) {
            fprintf(stderr,
                    "%s: no driver is bound to this device node; "
                    "check that its module is loaded\n", node);
        } else {
            fprintf(stderr, "open(%s): %s\n", node, strerror(errno));
        }
    }
    return fd;
}
```

Keeping the diagnostic specific saves the next person a round of guessing.

## What retrying cannot fix

Retrying an ENODEV is pointless in most cases because the state that produces it does not change by itself. Loading the module, installing the filesystem tools, or reattaching the hardware changes it. A service that depends on a device should declare that dependency to its init system so that the service waits for the device rather than failing on the first attempt.

## Not the same as ENOENT

ENOENT means the path does not exist. ENODEV means the path may exist but the device behind it has no working implementation for the call. A device node can be present and still produce ENODEV, and the reverse is also true: a missing node gives ENOENT, not ENODEV. Reading the errno together with the listing of the node is therefore the most reliable way to see which situation you are in.
