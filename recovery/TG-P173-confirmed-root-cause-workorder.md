# TG P173: confirmed hardware root cause and secure per-open backing design

Status: P172 booted and hardware root cause confirmed; P173 design review required; NO FLASH.
Diagnostic source 164ecaff208bd342e0772e5169c1ee49c31a63d3; baseline 92f8a33cd07a53e0ad1680003ed0718d955a7c3b.
Build run 46306586721. Evidence supplied by user: P172-FUSE-DIAG.txt, 70 diagnostic lines.

## Evidence
- UID 10347, device 145, persistent registrations (legacy=0).
- At 101.922788 register id=1 lower_mode=0xa801d flags=0x20000 (O_RDONLY).
- At 101.933927 OPEN kh=44 node=12970367434982418768 req_flags=0x20000 id=1 rc=0.
- At 102.094858 OPEN kh=47 same node and id req_flags=0x20002 (O_RDWR), lower still read-only.
- At 102.095340 WRITE_ERR kh=47 path=passthrough sync=1 pos=262144 count=8192 upper_mode=0xf801f upper_flags=0x20002 lower_mode=0xa801d lower_flags=0x20000 ret=-9.
- Independent repetition: id=6 at 102.390857, kh=48 read open, kh=62 write open at 102.499755, WRITE_ERR at 102.502047, node=12970367434982402864.
- Further WRITE_ERR kh=100 at 113.898449, kh=110 at 117.681593. Four errors, two nodes, identical mode/offset/count/errno. OPEN for kh=100 not recorded (rate limiting possible); don't infer precise association for that handle beyond matching node.
- Backing CLOSE IDs 1 and 6 occur later at 125.585515 and 125.636489; not evidence of a premature close.
- FMODE_WRITE=0x2; upper set, lower clear. P171/P172 fs/read_write.c do_iter_write rejects missing FMODE_WRITE with -EBADF; sync passthrough calls vfs_iter_write. No additional UID run needed to establish this defect. No P172 disabled-control capture yet.

## P173 design (not implemented)
Modern persistent registration should pin the backing path and server credentials, not impose the registered fd access mode on every app open. See upstream Linux 6.12 fs/fuse/passthrough.c, backing_file_open; modern CAP_SYS_ADMIN registration differs from TG Android MediaProvider policy. Legacy one-shot ioctl remains distinct.
Important newer upstream security fix: 19b18e01d0361ce495be153ecce80b581086ab3f, "backing-file: enforce append-only and immutable backing inodes", Oct 29 2026; stable backport discussion https://lore-kernel.gnuweeb.org/stable/20261107052805-failed-6.12-19b18e01d036@kernel.org/T/
It explicitly explains that vfs_open bypasses may_open; dentry_open in our pinned 4.19 calls vfs_open, so a naive reopen would be unsafe. Do NOT implement raw dentry_open alone, modify f_mode, reuse unauthorized writable handles, widen credentials, or disable SELinux/VFS checks.
Review requirements:
1. Persistent lookup obtains backing ref under existing IDR lock; use held path, reopen outside lock, with stored daemon credentials. Verify normal lower authorization checks using actual TG namei/open/LSM and sdcardfs rules. Check lower inode type, requested read/write/append access, mount write restrictions, immutable and append-only restrictions. Consider whether existing Android registration delegation is sufficient or must be narrowed; preserve existing daemon policy, do not bypass additional checks.
2. Derive lower open flags from authorized upper OPEN or CREATE request, not registration mode. CREATE occurs before finish_open and f_mode completion; use authoritative request flags. Strip creation/exclusive/noctty/truncate side effects; do not truncate twice (daemon/VFS already handles truncation). Review O_APPEND, O_DIRECT, O_SYNC, O_PATH, O_TMPFILE and F_SETFL semantics. Reopen must not create a new inode or resolve arbitrary path strings.
3. Keep per-open file reference distinct from registry reference, release exactly once on every success/error path. Existing legacy alias remains borrowed, no double fput. Preserve credential ref and mappings after backing ID close. Validate all release paths, including asynchronous I/O, mmap, ordinary RELEASE, open failure and connection teardown.
4. OPEN/CREATE errors: normal non-passthrough reply must still work. If server explicitly requests persistent passthrough and reopen is refused, fail closed; after successful FUSE OPEN send matching RELEASE via existing fuse_sync_release (set nodeid first); CREATE also balance FORGET and avoid inode/entry leaks. Review existing direct-I/O/cache semantics and normal fallback only if daemon protocol explicitly supports it. Do not return setup errors for ordinary reply without backing.
5. Shared mmap must respect lower access mode, append-only, immutable restrictions and mprotect potential. Review existing vma file reference/error handling separately; no permission widening. Sync, async, splice must maintain access restrictions and append behavior. Upstream security fix includes write/splice/mmap checks, not only open.
6. Retain P172 UID-filtered diagnostics, add narrowly scoped reopen result/flags logging if needed. No raw pointers or user paths. Only FUSE changes allowed.
7. Build with exact P172 source parent, original config/profile/toolchain and unchanged-file manifest gates; compare delta and compiled markers, inspect source changes with reviewer. No flash until candidate/package safety review. Original P171 binary equivalence remains not proven. P172 boot evidence does not validate every feature.
8. Hardware tests: original WhatsApp reproduction enabled, same UID, expect writable lower for O_RDWR and successful 8192-byte write; read-only upper never gains write access. Test concurrent read/read-write same node, O_APPEND incl F_SETFL, O_TRUNC/CREATE, rename/unlink, mmap/mprotect, legacy registration, backing close during open, error cleanup, passthrough-off control and storage regression. Confirm actual current rollback boot/ZIP/recovery before test; diagnostic off after. Use synthetic media.

Decision: review secure implementation contract before committing P173 source changes, because new open semantics change permission/lifetime boundaries; no more P172 diagnostic builds required for confirmed mismatch. 
