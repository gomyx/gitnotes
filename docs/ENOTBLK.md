# ENOTBLK: Block device required (errno 15)

ENOTBLK is the error returned when an operation that needs a block device, such as a disk partition or a loop device, is given a path that names something else, typically a regular file or a character device.

## Where it appears

The classic source is `mount(2)`. Mounting a regular file without first attaching it to a loop device fails with this value on Linux, because the kernel expects a block device node as the source. The message is terse, and the same failure can look like a generic mount problem to someone who does not know to check the source type.

Some `ioctl` requests that are meaningful only for block devices, such as those querying the device size or flushing its cache, return ENOTBLK when applied to a regular file or a terminal. Tools that probe a device with such calls treat the result as a sign that the object is not a disk.

On macOS and BSD-derived systems the value exists with the same number and meaning, but the disk-handling interfaces differ, so the specific calls that produce it vary. Check the manual page for the exact tool you are using.

## Recognising the mistake

The fastest check is the file type. `stat` shows what the path actually is:

```sh
stat -c '%F' /var/lib/images/disk.img
# regular file
ls -l /dev/sda1
# brw-rw---- 1 root disk 8, 1 ... /dev/sda1
```

A leading `b` in the mode string means block device, `c` means character device, and `-` means regular file. A disk image is a regular file, so it cannot be mounted directly as a block source.

## Fixes that work

For a disk image, attach it to a loop device first and mount the loop device. Most Linux distributions provide `losetup` for this. Attach with `losetup --find --show --partscan image.img`, which returns the device name, then mount the partition that appears under it. Detach with `losetup -d` after unmounting. The `mount -o loop` shortcut does the same attachment implicitly, which is why it works when the bare `mount` does not.

Partition tables inside an image appear as separate loop devices only when partition scanning is requested, which is what the `--partscan` option does. Without it, the whole image is one loop device, and the partitions inside it must be addressed with an offset instead. Reading the partition table with `fdisk -l` on the image file itself shows the start sector of each partition, and multiplying that sector number by the sector size gives the byte offset to pass along.

For a tool that expects a block device but receives a file, the cleanest fix is to pass the device node. Writing a tool that accepts either kind of argument and branches on the file type prevents this class of surprise.

## A check in Go

When a program must accept only real block devices, it can test the file mode before issuing device-specific calls. The mode bits in `os.FileInfo` tell the two apart.

```go
package main

import (
	"fmt"
	"os"
)

func requireBlockDevice(path string) error {
	fi, err := os.Stat(path)
	if err != nil {
		return err
	}
	if fi.Mode()&os.ModeDevice == 0 || fi.Mode()&os.ModeCharDevice != 0 {
		return fmt.Errorf("%s: not a block device (ENOTBLK)", path)
	}
	return nil
}

func main() {
	if err := requireBlockDevice("/dev/sda"); err != nil {
		fmt.Println(err)
	}
}
```

The check rejects character devices as well, because a terminal or serial port is not a valid block source either.

## Do not confuse it with ENOTDIR or ENODEV

ENOTDIR means a path component that should be a directory is not one. ENODEV means the device exists but the driver does not support the operation. ENOTBLK is narrower: the object is present and may be a perfectly good device, but it is the wrong kind for this particular call. Reading the errno alongside the file type usually settles which of the three applies.
