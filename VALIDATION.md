# Validation scope

Earlier separate USB OFF and ON paths have hardware success on one dual-RTX-3090 Windows PC: both GPUs unlocked and Windows entered automatically, with benchmark records. The internal AUTO EFI also has Secure Boot ON evidence for both GPUs, Windows return and same-boot benchmarks. Automatic Windows entry for that particular internal run was not separately confirmed.

The new USB AUTO EFI/installer and the updated internal AUTO installer have completed offline integration validation. This includes compilation, host/regression tests, packaged PowerShell worker checks and EFI-signature verification. It does not mean that the new USB AUTO package or the latest installer executables have completed a fresh physical installation and boot. Internal AUTO OFF hardware execution is also untested.

USB AUTO: 343 Rust host tests; 125 Python/PowerShell regression tests; 4 worker-encoding tests; 112 installer/UI/guidance checks; 18 packaged-resource/Windows-preparation checks. Five signature-negative cases were rejected.

Internal AUTO installer: 351 installer-host checks; 39 worker/selection checks; 129 Python tests; 343 Rust host tests. The previously successful signed EFI was retained. One pre-existing optional real-ROM test was ignored in each Rust run. Counts cover different test layers, not independent hardware trials.

This release updates external documentation and packaging only. Executables, signed EFI files, embedded tool ZIPs and corresponding-source ZIPs are unchanged. This validation document supersedes older status wording in embedded help and build-source documentation.

Recent internal ON FP16 medians were 123.48 TFLOPS on the x4 card and 122.19 TFLOPS on the display x16 card. Three trials per card and all 24 mode-reference checks passed. The display-card run retained background applications; older OFF comparisons also use a different driver. These are not new USB AUTO measurements or gaming-performance promises. Hardware evidence is limited to one ASUS X570 / Ryzen 9 5900XT / dual RTX 3090 / Windows 11 PC.
