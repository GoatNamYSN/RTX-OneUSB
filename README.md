# RTX OneUSB

**Prepare Windows GPU unlocking from one executable. Choose USB or internal-disk installation.**

RTX OneUSB is a public preview that connects PC/GPU checks, pinned asset preparation, backups, Windows preparation and installation. After boot-time diagnosis and an independent comparison, pressing U requests unlocking followed by Windows handoff. Installing the files alone does not unlock a GPU.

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
