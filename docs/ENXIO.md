# ENXIO: Device not configured

ENXIO is errno value 6, which indicates that a request addressed a device or a special file that has no working backing behind it, so the system cannot carry out the operation at all.

## Wording on each system

The text attached to this value differs by platform. BSD-derived systems describe it as "Device not configured", while Linux reports "No such device or address" for the same number. Programs should test the numeric constant rather than matching on either message, because translated or localized builds change the wording further.

## Calls that return it

Opening a device node usually produces this result when the node exists but the hardware behind it is absent or has not been configured. Serial lines, tape drives, and some terminal devices can behave this way when they are unplugged or disabled. A few other interfaces return it when a required resource is not available to the caller, but in practice device opens are the common source, and the message often points to a stale entry in the device directory rather than a fault in the program.

## The FIFO case

A named pipe opened for writing without blocking fails with this value when no process has the pipe open for reading. This is a normal condition for a producer that starts before its consumer, and it is not an error to panic about. The producer can wait briefly and try again, or it can open the pipe in blocking mode and let the kernel hold it until a reader arrives. The example below shows the nonblocking form and treats the failure as a signal that no reader exists yet.

```python
import errno
import os

def open_fifo_for_writing(path):
    try:
        return os.open(path, os.O_WRONLY | os.O_NONBLOCK)
    except OSError as exc:
        if exc.errno == errno.ENXIO:
            return None
        raise
```

The function returns None rather than raising, so the caller can decide how long to keep waiting before giving up.

## Device nodes without hardware

Device files in a directory do not guarantee that a device is present. Removing hardware usually leaves the node behind, and opening it afterward triggers this error. A program that discovers devices by listing the directory should handle the failure by skipping the entry and noting it, rather than halting the scan.

## Diagnosing the cause

A quick way to narrow things down is to check whether the device is listed by the system's hardware inventory and whether the expected driver is loaded. The device name in the error usually identifies the subsystem involved. If the device is present and still fails, the configuration step that enables it is the next suspect, and that step belongs to the operator's setup notes rather than to the program's own code.

When the failure appears only under load or after a restart, look at the startup order of the services involved. A device that a helper process configures during boot may not be ready when the program first opens it, and the error then disappears once the helper finishes. An explicit readiness check, or a short bounded retry with a clear log message, documents the dependency and avoids a silent failure on the next boot.

Containers and virtual machines add another layer to this error. A device passed through to a guest may vanish when the host reconfigures it, so a guest-side program that opens the node should expect the failure and recover by reopening the device once the host finishes.

Logs for this condition should include the device path and the time of the failed open. Those two details are usually enough to correlate the failure with a hardware event or a configuration change made around the same moment.
