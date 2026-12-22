# EOWNERDEAD: Previous owner died

EOWNERDEAD is returned by a robust lock to the thread that acquires it after the previous holder exited without releasing it, and it hands the new holder the job of checking the protected data before it proceeds.

The value is 105 on macOS and 130 on Linux, and the text reads "Previous owner died" on both. Because the lock call succeeds in this case, the error is better described as a notice than a failure, and the caller must act on it before it uses the protected state.

## What the caller receives

When a robust mutex is locked and the owner has died, the lock call returns EOWNERDEAD and the mutex is held by the caller. The caller is then in an unusual position. It owns the lock, but the data behind it may be half-written, so it has to verify or repair the data first. Only after that work is finished should it mark the mutex consistent.

If the caller simply uses the data, it may act on a partial update, which can be worse than failing outright because nothing signals the problem later.

## Working with the notice

The required sequence has three steps. First, inspect the protected structure and decide whether it can be made valid. Second, if it can, repair it and call the function that marks the mutex consistent. Third, unlock as usual. If repair is impossible, unlock without marking consistent, which moves the lock to the unrecoverable state described by the companion errno.

Some designs choose to rebuild the structure from scratch instead of repairing it. That is acceptable when the data is a cache or a queue whose contents can be regenerated, and it is not acceptable for records that cannot be reconstructed.

## Example in C

The sketch below uses a simple validity check and a rebuild function supplied by the caller. The key point is the order of calls, which the example keeps explicit.

```c
#include <errno.h>
#include <pthread.h>

extern int structure_is_valid(void);
extern void rebuild_structure(void);

int enter_region(pthread_mutex_t *m) {
    int rc = pthread_mutex_lock(m);
    if (rc != EOWNERDEAD)
        return rc;
    if (!structure_is_valid())
        rebuild_structure();
    return pthread_mutex_consistent(m);
}
```

After `enter_region` returns zero, the caller must still unlock the mutex when it is finished. Forgetting that step leaves the lock held by a thread that has moved on.

## Setting up the lock

A robust mutex must be created with the robust attribute, and the attribute is set before initialization. The lock is then also shared between processes if the memory it lives in is shared, which is the common case for this error. Confirm the attribute is supported on the target platform, because the setup calls can fail on systems that lack the feature.

## Mistakes to avoid

The most damaging error is using the data straight away because the lock succeeded. The second is calling the consistent function without checking the data, which hides corruption. The third is forgetting that the lock is held after EOWNERDEAD, so the program stalls on its next attempt if it does not release it.

## Logging the recovery

Record each time the notice arrives, with the name of the lock and the repair outcome. A lock that reports the notice regularly points to a process that crashes while holding it, and that crash is the defect to fix. Counting these events is more useful than counting successful locks, because the successful ones say nothing about the crashes that the notice was designed to catch.
