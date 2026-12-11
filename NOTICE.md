# Source and input provenance

RTX OneUSB includes modified source from `physicsdolphin/nv-uefi-unlocker`, version 2.1.11, commit `a06aecf1bfdf9ded45e6c3e0658c6e4d1daa6bc3` (https://github.com/physicsdolphin/nv-uefi-unlocker). The upstream copyright notices are retained in source. The project and modifications are GPL-2.0-only; see LICENSE. Changes include per-PC diagnosis/binding, Windows handoff, multi-GPU policy, BCD semantic checks, collection helpers and offline packaging/tests. Source packages must accompany binary distributions; include the corresponding locked dependency sources and build instructions.

Rust dependencies retain their own licenses in the supplied vendor directory. Rust, MSVC and the Windows SDK are separately installed toolchains, not included here. Do not relicense third-party components as original project work.

Firmware is NOT covered by this project's GPL merely because a tool processes it. No firmware payload, VBIOS/PROM dump, Windows BCD or device-specific snapshot is included in the public package. Acquisition is explicit and local; the caller must have permission to obtain/use each input. This is not a conclusion that firmware redistribution is permitted.

The exact URLs and SHA256 values are in `tools/asset_pipeline.py`:

- NVIDIA kernel module source archive 610.43.03 from download.nvidia.com.
- Arch Linux nvidia-utils package 610.43.03-1 from archive.archlinux.org (contains NVIDIA files; Arch hosting does not change their license).
- `gsp_rm_boot_dbg.bin` from xrip/cmp50hx-unlock on GitHub. This is a third-party hosted binary, not a download from NVIDIA's official host. Its bytes are hash-pinned; the URL uses a moving branch and availability is not guaranteed. No fallback binary is accepted.

Input hashes establish byte identity, not authorship or redistribution rights. Generated firmware and target-PC preparation files stay local and are deliberately excluded from the release. If an input is unavailable or differs, preparation stops.
