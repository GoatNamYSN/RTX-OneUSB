# RTX OneUSB

**Prepare Windows GPU unlocking from one executable. Choose USB or internal-disk installation.**

> **League of Legends / Riot Vanguard warning:** Compatibility is not guaranteed. Secure Boot ON and a successfully signed EFI do not guarantee that Vanguard accepts the boot policy. Testing encountered `VAN: STATUS_SB_POLICY` and `VAN: RESTRICTION: 3`. Returning to normal Windows boot or removing the USB does not remove a certificate enrolled in firmware. If reliable League access is essential, retain your working stock configuration rather than assuming this tool is compatible. Read the [Vanguard warning and recovery guidance](USER-GUIDE.md#league-of-legends-and-riot-vanguard).

RTX OneUSB is a public preview that connects PC/GPU checks, pinned asset preparation, backups, Windows preparation and installation. After boot-time diagnosis and an independent comparison, pressing U requests unlocking followed by Windows handoff. Installing the files alone does not unlock a GPU.

**Start with the [detailed user guide](USER-GUIDE.md):** package selection, prerequisites, certificate trust, installation, first diagnosis, U confirmation, status interpretation, troubleshooting and removal. [한국어 사용 안내](USER-GUIDE.ko.md).

**Earlier separate USB Secure Boot ON and OFF paths successfully unlocked two RTX 3090s and entered Windows automatically on one test PC. The AUTO packages have completed compilation, host, regression and EFI-signature validation.** The internal AUTO EFI also has Secure Boot ON hardware evidence for both GPUs, Windows return and same-boot benchmarks.

| Package | Destination | Download |
|---|---|---|
| USB | A selected FAT32 USB drive | [USB AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-USB-Auto.zip) |
| Internal | An internal ESP; a dedicated ESP is recommended | [Internal AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-Internal-Auto.zip) |

Both automatically detect Secure Boot ON/OFF without changing BIOS settings or enrolling keys. ON requires firmware trust in the EFI signer. OFF does not require enrollment of that certificate. Each state has its own diagnostic baseline. Keep the packages in separate extracted folders: their installer executables have the same name.

The new USB AUTO package has not yet been installed to a real USB and booted. The latest installer executables have not yet performed a real installation, and internal AUTO OFF hardware execution remains untested. These are specific gaps in the integrated packages, not a claim that the earlier ON/OFF paths were never hardware-tested. See [validation scope](VALIDATION.md) and [한국어](README.ko.md).

After extracting the selected package, read START-HERE.ko.md and the included installation/recovery documentation before use. This preview does not guarantee other PCs, every RTX 20/30/40 model, gaming gains, long-term stability or anti-cheat compatibility. Windows installers are not Authenticode-signed; the EFI signatures are separate.

Each package includes corresponding source, vendored dependency source, build instructions, public signer certificate and checksums. Private keys, firmware payloads, Windows BCD, per-PC preparation files and raw logs are excluded. Inputs are prepared locally with pinned hashes.

Based on modified [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) source. See the included LICENSE and NOTICE.md. No claim of being the first Windows dual-GPU success or the original author of all unlocking techniques is made.

Before changing firmware keys, copy the extracted package’s `SecureBoot-Recovery` folder to a separate FAT32 USB. Keep private keys/PFX files off the USB. Read the [key recovery guide](SECURE-BOOT-KEY-RECOVERY.md).

Downloads include corresponding source and locked dependency sources in `rtx-oneusb-installer-source.zip`. See [release assets](https://github.com/GoatNamYSN/RTX-OneUSB/releases/tag/v0.1.0-preview.1) and [SHA256 checksums](SHA256SUMS.txt).

## What is included today

| Capability | Current behavior |
|---|---|
| Windows setup | Packaged EXE; no separately installed Python/compiler needed to run Setup |
| USB preparation | Existing FAT32 destination, backups and copy/hash checks; no formatting |
| Internal preparation | Existing ESP, verified file staging and separate boot registration; no partition creation |
| Secure Boot AUTO | Reads ON/OFF and keeps separate baselines; does not enroll keys or change BIOS |
| Display card | Explicit selection for release/handoff; not a Windows gaming-GPU preference |
| Unlocking | UEFI diagnosis/comparison followed by explicit U confirmation |
| Internal removal | Receipt-bound dedicated files/entries; actual removal remains hardware-untested |
| Updates and persistence | No supported in-place updater, one-click version restore or unattended every-boot mode |

The EFI is self-signed, not Microsoft-signed. Firmware trust in the supplied public certificate does not establish anti-cheat compatibility. The installer EXE's unsigned Authenticode status is a separate matter.

## Measured results, with limits

**Four successful unlock cases: one tested by the project team and three reported by users.**

| Source | GPU configuration | Evidence |
|---|---|---|
| Project test | Two desktop RTX 3090s | Both cards unlocked in one Windows 11 PC, with per-card benchmarks |
| User report 1 | Two desktop RTX 3090s | USB AUTO verification passed on both cards; the user provided before-and-after benchmarks |
| User report 2 | RTX 3080 Laptop GPU | User-reported mobile GPU unlock |
| User report 3 | RTX 4090 and RTX 3080 Ti | One user reported unlocking both cards. Counted as one report; the comment did not specify whether they were in the same PC |

### Project measurements · dual RTX 3090

| RTX 3090 | Dec 11 baseline | Nov 14 USB unlock | Difference |
|---|---:|---:|---:|
| x4 | 68.34 TFLOPS | 123.36 TFLOPS | +80.5% |
| x16 | 70.00 TFLOPS | 122.18 TFLOPS | +74.6% |

Each value is the median of three per-card 4096×4096 FP16 GEMM trials with FP32 accumulation on the same Windows 11 PC, using the same binary, driver 621.24, 285 W limit and CUDA/cuBLAS 12.6. The operator reported that the unlock was not applied for the baseline boot. Starting utilization and VRAM on x16 were 10% and 4,984 MiB at baseline versus 0% and 2,059 MiB in the USB unlock run. The operator also observed faster model training and inference in use; workload timings and throughput were not recorded.

Our separate internal-install run with Secure Boot on measured 123.48 TFLOPS on x4 and 122.19 TFLOPS on display x16.

### User field report · dual RTX 3090, USB AUTO

One user tested public preview `v0.1.0-preview.1` on Windows 11 with driver 621.47 and Secure Boot off. They measured the baseline after a cold boot without USB and reported `all_verified=true` for both cards after the USB unlock. These are their same-day PyTorch medians from three runs per card. The project team has not independently reviewed the raw logs.

| GEMM (TFLOPS) | GPU 0 baseline → unlocked | GPU 1 baseline → unlocked |
|---|---:|---:|
| FP16 | 56.57 → 107.14 | 69.06 → 116.43 |
| BF16 | 59.38 → 100.80 | 69.51 → 117.91 |
| TF32 | 28.78 → 47.21 | 34.77 → 58.82 |
| Ordinary FP32 | 19.51 → 19.25 | 25.31 → 24.96 |

Dense tensor GEMM throughput was **1.64–1.89× baseline** on this system. The user's IQ4_XS quantized MoE model decoded at 69.4 → 68.3 tokens/s, and warm LTX-2.5 INT8 video generation took 24.3 → 25.4 seconds (median of three unlocked runs). Neither workload showed a speedup in these tests. These measurements are from two desktop RTX 3090 cards.

### Operating cautions

- **BCD settings-change refusal** — This user repeatedly saw `field=key-removed`. First check that the current Windows boot configuration is the one you intend to use. In this case, rerunning `Prepare-USB.ps1` from the same USB in Windows on the target PC captured a fresh BCD reference. Both cards then passed verification. If the change is unexpected, preserve the existing records and investigate it first.
- **Display GPU near its VRAM limit** — The user reported one `0x116` blue screen while an inference engine occupied about 23.7 of 24.5 GB on the GPU driving the monitor. On a similar setup, reduce the engine's VRAM use or move the workload to the secondary GPU. This single event does not establish the cause or a safe VRAM threshold.

## Help and recovery

- [Step-by-step operation and failure handling](USER-GUIDE.md)
- [Certificate removal, factory-key restoration and re-enrollment](SECURE-BOOT-KEY-RECOVERY.md)
- [What has and has not been hardware-tested](VALIDATION.md)

The detailed web guide supplements the unchanged downloadable package documentation. It adds explanations; it does not introduce new executable features or new hardware-validation results.
