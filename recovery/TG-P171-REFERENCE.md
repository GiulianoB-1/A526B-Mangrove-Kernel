# P171 reference provenance (hardware-tested flashable ZIP)

Original workflow run: https://github.com/GiulianoB-1/A526B-Mangrove-Kernel/actions/runs/39308964476
Original workflow job: 118253297030
Original workflow SHA: 743b3b2bda86f50e6fc08fb6b90775bb0e61406b
Recovery run: https://github.com/GiulianoB-1/A526B-Mangrove-Kernel/actions/runs/46274792660

The original job logs match both the SHA256 of the user-supplied ZIP and its extracted Image. Artifacts are no longer listed. The profile path and checksum come from the original successful job logs, not from an assumption about the current profile.

- TG upstream: 6bf351bdf18bdb228db79e66f14a7a9c0178e5d7
- BakaSU upstream: 239e1e8871b8fcd51a6e5b3002e0ba522fdd99fb (v4.2.0-rc3)
- AnyKernel3: 1c9a500dd4aa8081952523126e97eb155aed941b
- AOSP Clang: 9344e2cd672890d122f7b637885abe6e91758eef (r596125)
- Profile: profiles/p170-v2-bias-mitigated.autofdo
- Expected profile SHA256: c36d40e7e75a07cf3bfcee0e20c4e804f21a24978a256c09e145ee8f2d737891
- Original ZIP SHA256: d0dfce73e8902fa8c261c2e8195d3bb80dafebbf17dc8de7f69107b7abccbee5
- Original Image SHA256: f853c781936057c7171a05dc2a9e1dcfc68bbbb79bc7493ed4de5a28df344de7
- Original vmlinux SHA256: a87dfe3c18dedcbfee21162a5cf5b36d592f76c6cbdfc67d2175fd93235b946f
- Original embedded config SHA256: a4d67aa594a580e372edbe831db40cf265c76a7b6004bf270b97e2c066684beb
- Normalized config SHA256: 592dbce0be6c77db6e6a7dda779ad6284c56b14821b3d5800943188723715c60

Normalization: sort the 5452 lines matching CONFIG_NAME=value or # CONFIG_NAME is not set; join by LF and append one LF.

Original log source cache keys:
- a52xq-base35633887441-p134-src-v1-Linux-da73edc3acb2d0f22741e51a455cd206f88727e138ed513c1b5b1ef0f32e7992
- a52xq-p166-source-v2-r596125-13a72dd88107deb3cb8d6e021165b2eebece43af35663ecc414a0f2f070d0e4e
- a52xq-p167-source-v1-r596125-4fdee4648b6492b7fb2c8b7ff5be9323720c15e02cdd23d93fe99177f7eda1c5
- a52xq-p168-source-v1-r596125-3a23893e9d66556490dd249dc3a04141696c6511e007ae44b24ecc6dfa8b658f

## Promotion gate
Compare the recovered profile to its historical SHA256, compare the normalized final config to the hardware reference, review original source cache versus reconstruction provenance and all inherited audits, and investigate all binary/symbol discrepancies before promoting any source. Hostname, timestamp, path and toolchain/build metadata can affect binary hashes; a normalized config match by itself is not proof of source equivalence. Original System.map content was not recovered. No flash authorization. No P172 code edits. No permanent baseline tag until reviewed. Recovery artifacts remain temporary and must be downloaded and preserved promptly.
