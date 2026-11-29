# P172 FUSE diagnostics: pre-flash review request

Status: compile PASS, review required, NO FLASH. No installation ZIP created.
Source: GiulianoB-1/A526B-TG-Source@164ecaff208bd342e0772e5169c1ee49c31a63d3
Parent: 92f8a33cd07a53e0ad1680003ed0718d955a7c3b
Build: https://github.com/GiulianoB-1/A526B-Mangrove-Kernel/actions/runs/46306586721
Raw Image artifact: 15328843802; audit artifact: 15328849003.
Image SHA256 db748bdf2808a5a0758d337fa13bb646f0bf862f94c9edd380b32ad845407c54
System.map SHA256 323123d1b41d47997d24bd864178a7c31125d5d80e45ead64679da1ed519dcdc
Config SHA256 a4d67aa594a580e372edbe831db40cf265c76a7b6004bf270b97e2c066684beb
All four downloaded SHA256SUMS entries independently checked.

## Review scope
Five changed FUSE files only. CI verified 79848 unchanged archive entries and exact five changed blobs, exact raw config, BakaSU 35171 / v4.2.0-rc3-239e1e88-dirty@BakaSU, manual-hook ABI audit and all seven markers. No modifications to FUSE selection, reference counts, locks, returned I/O status, credentials, or writeback negotiation were intended.
Review actual diff:
https://github.com/GiulianoB-1/A526B-TG-Source/compare/92f8a33cd07a53e0ad1680003ed0718d955a7c3b...164ecaff208bd342e0772e5169c1ee49c31a63d3

Static review: registration snapshots file mode/flags before publishing ID; close logs after unlocking and before put; OPEN/CREATE log setup result without changing it, and FINISH records selected fops. Write wrappers snapshot owned file metadata before call and log only scalar values afterward. UID parameter defaults to -1 and mode 0600. Actual runtime path and error are to be verified, not presumed.
Limitations: registration/close logging is global while enabled and rate limited; events may be dropped or reordered under concurrency. No final async completion logging, no splice/mmap tracing. Wrapper adds a small branch even when disabled. Path/mode logs are not proof of exact lower VFS failure without correlation. Review these limitations before hardware test.

R4 comparison is against reconstructed P171, not original boot-tested vmlinux. R4 found 388912 changed executable words all classified as immediate-only by the mask audit; no unclassified word changes, normalized text/BSS symbols match. This supports relocation hypothesis but is not proof of semantic equivalence. Do not mark original P171 equivalent or P172 hardware verified.

## Packaging decision for review
Original user-provided P171 ZIP is available and independently SHA256 verified:
d0dfce73e8902fa8c261c2e8195d3bb80dafebbf17dc8de7f69107b7abccbee5
Original embedded Image SHA256:
f853c781936057c7171a05dc2a9e1dcfc68bbbb79bc7493ed4de5a28df344de7
Original installer supports a52xq/a52xqxx/SM-A526B and writes /dev/block/by-name/boot, non-slot.
Original installer patches sched_eevdf=1 and sched_cass=1 and recreates /data/adb/modules/touchgrass-vulkan-re (system.prop debug.renderengine.backend=skiavkthreaded), BEFORE write_boot. That is an existing installer side effect, not a new P172 feature. It may overwrite changes to that module. Confirm acceptable before packaging or explicitly review a minimal installer variant.
Proposed: reuse verified original ZIP as template, replace Image with pinned P172 Image, update BUILD-INFO and display-only kernel.string to P172, preserve all other entry contents and modes, assert exact allowed delta and Image hash, unique diagnostic ZIP name, checksum. Never replace original rollback ZIP. No installation package made yet.

## Hardware procedure (only after explicit review approval)
1. Keep original P171 rollback ZIP and separate current boot backup, ensure recovery access. Record ROM, existing kernel version and current passthrough property.
2. Boot diagnostic build with parameter disabled. Check version, root, normal boot and storage. Confirm compiled marker parameter location (expected /sys/module/fuse/parameters/tg_diag_uid; locate via find if different). Expected initial value -1. Do not weaken SELinux to access it.
3. Determine current WhatsApp UID with adb shell cmd package list packages -U com.whatsapp (verify exact package/user; historical UID is not authoritative). Set actual UID using existing root shell and confirmed parameter path. Do not enable for all UIDs.
4. Collect continuous root dmesg with TG_FUSE_DIAG filtering and existing strace procedure; start before reproducing. Record one failing download. Use synthetic/non-sensitive media. Correlate dev+kh, node, reply id, access flags/mode, sync, position/count, ret. FMODE_READ=0x1, FMODE_WRITE=0x2 (verify against pinned header); -9 is EBADF.
5. Set parameter back to -1. Repeat matched control with persist.sys.fuse.passthrough.enable=false and reboot; re-enable parameter only for reproduction and disable afterward. Restore original property and boot state after tests as appropriate. If a boot/regression failure occurs, roll back rather than attempting repeated writes.
6. Evidence criterion: synchronous passthrough write returns EBADF, writable upper file and lower lacks FMODE_WRITE; correlate actual backing association. If ordinary/direct or lower write mode present, investigate alternate cause. No speculative permission bypass or automatic fallback.

Review request: confirm instrumentation lifetime and flag observations, packaging scope, and test/rollback procedure. NO FLASH until separately approved.
