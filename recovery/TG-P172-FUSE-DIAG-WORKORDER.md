# P172 FUSE diagnostic work order (NO FLASH, pending baseline review)

Source: GiulianoB-1/A526B-TG-Source@92f8a33cd07a53e0ad1680003ed0718d955a7c3b.
Direct build R2 run 46297587047 passed; archive source closure and raw config match.
R3 run 46301504604 is still in progress when this work order is written. Do not infer machine-code equivalence from identical symbol addresses.
Original daily-driver P171 binary equivalence remains unproven.

## Source facts and hypotheses

- fs/fuse/backing.c:fuse_backing_open_common() obtains a file with fget(fd), checks read_iter/write_iter existence, regular-file restriction for persistent registration, stack depth, then saves the file and daemon credentials. File operations existing does not establish file access mode.
- Persistent IDs hold a registration reference until BACKING_CLOSE, and each successful lookup takes a separate reference. Legacy ioctl-126 IDs transfer the registry reference on OPEN. Keep these ownership rules unchanged.
- fs/fuse/passthrough.c:fuse_passthrough_setup() associates backing->file with ff without validating upper/lower access compatibility. It receives no upper struct file.
- fs/fuse/file.c:fuse_do_open() invokes setup before assigning ff->nodeid and file->private_data; do not read those fields there as initialized. Pass nodeid explicitly if logging ordinary OPEN.
- fs/fuse/dir.c:fuse_create_open() invokes setup after assigning ff->nodeid but before finish_open(). Use the CREATE request flags and reply node ID; do not assume file->f_mode is finalized at that point.
- fs/fuse/file.c:fuse_finish_open() can select fuse_direct_io_file_operations. fuse_direct_write_iter() does not use the passthrough write iterator. Thus an attached backing file is not sufficient evidence of the actual I/O path.
- fs/fuse/passthrough.c:fuse_passthrough_write_iter() uses vfs_iter_write() for synchronous I/O, call_write_iter() for async I/O.
- fs/read_write.c:do_iter_write() returns -EBADF when FMODE_WRITE absent and -EINVAL when FMODE_CAN_WRITE absent. Lower filesystem/daemon may also return errors. A wrong-mode lower file is a plausible hypothesis, not a confirmed explanation.

## Proposed diagnostics, not yet implemented

Use a separate P172 diagnostic branch only after R3 review. Preserve P171 main and do not flash without review.
Prefer an opt-in debug control, disabled by default. Use bounded/rate-limited logging and no paths, payloads, raw pointers, credentials, or personal filenames. Capture app UID before override_creds; do not use daemon UID as an app filter. Use an explicit runtime target UID supplied for the current installation rather than hardcode a historical WhatsApp UID. Registration is performed by the daemon, so do not filter registration by app UID.

1. OPEN and CREATE: record operation, requested access flags, reply flags, backing ID, kh, node ID, setup return status and upper/lower mode when valid. Only inspect lower file after successful setup. Read final upper mode and selected direct-vs-normal I/O mode at fuse_finish_open().
2. Registration/close: record successful registration ID, lower access flags/mode, legacy/persistent kind and lower filesystem type; log registration after allocation with the locally owned reference still valid (or snapshot fields before publication); never dereference a removed object after put. Close/removal and lookup logging must not introduce races, lock inversion or extra refs.
3. Actual write path: distinguish passthrough, ordinary non-passthrough and direct-I/O. Capture kh, node ID, fh, pre-override app UID, position/count, sync/async, upper/lower f_mode and flags, and result. Log anomalous access mismatch and -EBADF/-EINVAL even if common success events are rate-limited. Do not inspect a lower file after releasing its owning reference. Record original position/count before the iterator consumes them.
4. For async requests, differentiate submission result from completion and preserve original completion semantics. Start with sync path and explicit -EIOCBQUEUED reporting if needed; avoid expanding scope unless traces require it.
5. No change to backing selection, VFS access checks, flags, ioctl ABI, credential override, refcount/lifetime, locks, writeback-cache negotiation, splice or mmap behavior. No fallback or permission bypass in P172.

## Hardware acceptance

Use the original retained P171 flashable ZIP as rollback. No flash until separate review approves candidate. Compare enabled and disabled passthrough on the same ROM and app; record exact kernel version and actual UID. Capture kernel logs and strace around WhatsApp download, matching the failing write and overlapping read/write opens. Also run controlled concurrent open/write tests; these are not evidence of WhatsApp equivalence unless actual passthrough dispatch is observed.

Root cause criterion: on the failing upper writable file, show the sync passthrough write using a lower file lacking FMODE_WRITE with -EBADF from the write path, plus OPEN/CREATE registration evidence identifying the actual association. If direct or ordinary FUSE path returns the error, investigate that path instead. If FMODE_WRITE is present, investigate lower filesystem/daemon response and flags; do not apply the mismatch fix speculatively.

P173 fix requires separate review, including both OPEN and CREATE, correct reference release and legitimate daemon-backed fallback semantics, VFS mode enforcement and regression tests. A successful diagnostic build alone does not authorize flash.
