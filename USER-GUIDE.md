# RTX OneUSB user guide

[한국어](USER-GUIDE.ko.md) · [Downloads](README.md) · [Validation scope](VALIDATION.md)

## What the tool does

The Windows installer checks the PC, GPUs and destination, prepares assets, and installs a preboot program to USB or an internal EFI System Partition (ESP). Unlocking happens later in UEFI. Completing installation does not mean a GPU is currently unlocked.

The interface targets one or two NVIDIA GPUs and identifies the display-connected card separately. Code paths for RTX 20/30/40 families do not establish compatibility with every model. Hardware evidence is limited to one dual-RTX-3090 Windows PC. This is not a VBIOS-flashing installer.

## Choose a package

| | USB | Internal |
|---|---|---|
| Destination | Existing FAT32 USB | Existing ESP on the same internal GPT disk as C: |
| Start | Select USB in the firmware boot menu | Select the separately registered RTX OneUSB entry |
| Preparation | Check the USB and existing data | Dedicated ESP recommended; installer does not create it |
| Default boot | Preserved | Existing order preserved; new entry appended |
| Unlock request | U after successful diagnosis/comparison | U after successful diagnosis/comparison |

Extract the packages into separate folders; the Setup executables have the same name. Do not rename a USB EFI and install it internally. AUTO means automatic Secure Boot state detection, not automatic BIOS changes or unattended unlocking on every boot.

## Before installation

1. Confirm that the normal Windows Boot Manager works. Save your work and retain important backups and any previously working package.
2. Use UEFI Windows and supported GPUs. The current preparation path requires a fully decrypted system drive. Suspending BitLocker protection is not full decryption. The installer does not change encryption or BIOS settings.
3. Compare the ZIP SHA256 with the release checksums and extract into a fresh local folder. Running Setup does not require separately installing Python or a compiler; rebuilding from source has separate requirements.
4. Asset preparation needs network access and the required Windows administrator permissions. Do not substitute arbitrary binaries when a download or pinned hash check fails.
5. Confirm the destination and the actual display-connected GPU. This selection controls display release/handoff order; it does not select the Windows gaming GPU. Keep monitor connections unchanged after preparation.

Setup is not Authenticode-signed. The boot EFI signature is separate from Windows executable signing.

## Secure Boot and the certificate

| State | Requirement |
|---|---|
| OFF | Enrollment of this EFI certificate is unnecessary; preparation and diagnosis still apply |
| ON | Firmware must trust the EFI signer; public-certificate enrollment is a separate operation |
| Unknown | The tool must not assume OFF |

The supplied EFI uses a **self-signing certificate**. It does not impersonate a Microsoft signature or represent Microsoft product approval. Adding its public certificate to firmware db authorizes that signer. The public certificate is not the private signing key. Importing it into the Windows certificate store does not enroll it in firmware.

Preserve existing PK, KEK, db and dbx and follow the board manufacturer's procedure. Do not replace PK with the application certificate or overwrite the entire db. Before key changes, copy `SecureBoot-Recovery` to a separate FAT32 USB and read the [removal, restoration and re-enrollment guide](SECURE-BOOT-KEY-RECOVERY.md). A private key/PFX is not needed and should not be placed on USB.

Secure Boot acceptance and anti-cheat acceptance are different. Vanguard compatibility is not guaranteed. Moving to internal storage or booting stock Windows does not remove an enrolled certificate.

## Install to USB

Read the [League/Vanguard warning](#league-of-legends-and-riot-vanguard) before installation.

1. Run the USB package's `RTX-OneUSB-Setup.exe` and wait for PC discovery.
2. Check the USB letter, label and capacity. Do not identify it by drive letter alone. Setup does not format it.
3. Confirm the display-connected GPU and start installation.
4. Wait for download, pinned-input checks, Windows preparation, existing-USB backup and verified copying.
5. Check the success result and backup location. If installation is incomplete or fails, preserve the report and do not boot the incomplete installation.

Setup does not unlock a GPU or restart Windows automatically.

## Install internally

1. Check the selected disk, partition, size and free space. A dedicated ESP is recommended. Setup does not shrink C:, create partitions or format them.
2. Current assets total approximately 189MiB, plus EFI/preparation files and reserved space. Do not assume a 100MiB ESP is sufficient. Actual allocation and free-space checks determine whether installation can proceed.
3. Confirm the monitor GPU and install the files. They are staged and verified before publication. This does not promise power-loss atomicity on FAT32.
4. Only after successful installation at the intended location, use the separate boot-entry registration action. File installation alone does not register it.
5. Retain the registration result and receipts. The new entry is appended; the existing Windows loader is not overwritten. RTX OneUSB is not automatically made the next/default boot choice.

Existing or partial installations are preserved and cause refusal. There is no supported in-place updater in this release. Do not mix versions by manually overwriting files.

## Diagnosis, unlocking and Windows return

1. Save work, restart, and select the prepared USB or internal RTX OneUSB from the manufacturer's one-time UEFI boot menu. Menu keys vary by board.
2. On the first run for a Secure Boot state, collect the baseline. **Do not press U during the first diagnosis.** If the tool returns to firmware, select Windows Boot Manager.
3. A later run independently compares the current state with that baseline. **Request unlocking only when the checks pass and the U prompt appears.** Two boots alone do not prove readiness.
4. Display output may disappear while the display card is released. The normal path hands off to Windows; a blank screen alone does not prove success.
5. Record the latest outcome and how Windows returned: automatically, through Boot Override, or after a restart/power action. Performance checks must refer to the same Windows boot.

ON and OFF baselines are separate. Do not rename one into the other. GPU, monitor, Windows or boot-setting changes can invalidate preparation. Investigate a refusal and regenerate preparation/diagnosis when required; do not bypass checks or replace expected hashes arbitrarily.

## Understand the status

| Observation | Establishes | Does not establish |
|---|---|---|
| Installation complete | Files placed and verified | Current GPU unlock |
| Boot entry registered | Entry written and read back | Firmware actually executed it |
| First diagnosis complete | Baseline collected | Unlock complete |
| Older successful log | Success recorded for that run | Success in this Windows boot |
| Windows display returned | Windows was reached | Both GPUs unlocked, performance or stability |
| Same-boot per-card correctness and benchmark | Results under those conditions | Equal gains in all games or AI tasks |

This release does not provide an integrated end-user status dashboard or one-click benchmark. Keep execution logs and performance measurements distinct.

## Troubleshooting and recovery

| Symptom | Action |
|---|---|
| Hash, capacity or preparation failure | Do not boot; retain errors, backups and receipts before investigating |
| Wrong installation destination | Do not register a boot entry; identify written files from the receipt |
| Wrong monitor GPU | Correct preparation before U and repeat diagnosis; a working display does not validate the selection |
| Internal entry missing from boot menu | Return through Windows Boot Manager; inspect registration, GPT path and signature |
| No U prompt; returns to firmware | Inspect the latest refusal stage; repeated boots do not bypass it |
| Signature rejection | Check Secure Boot state and exact EFI/certificate match; do not delete all keys |
| Anti-cheat policy error | Record the exact code and follow vendor support guidance; signing success is not game compatibility |

The current operational stop criterion is **more than two minutes after U without observable display or progress**. This is not a universal hardware-failure deadline. Stop additional input/retries, shut down and return using Windows Boot Manager. For USB, remove that USB after shutdown. For internal installation, select Windows Boot Manager in firmware Boot Override. If normal shutdown is unavailable, follow the manufacturer's forced-shutdown procedure. Preserve the wait duration, recovery actions and logs afterward.

Internal removal targets only the dedicated installation's matching files and boot entries, using its receipt. Actual ESP/NVRAM removal remains host-mock validated, not hardware-validated. Removal does not delete the partition, return space to C:, restore BIOS keys or reset the GPU's current state. Do not force deletion when files changed, receipts are missing or ownership is unclear.

## Measurements and validation

| Record | FP16 tensor GEMM |
|---|---:|
| x4 observed pre-unlock-level measurement | 68.71 TFLOPS |
| Later measurement on that x4 card | 122.63 TFLOPS, approximately +78.48% |
| Internal AUTO ON, x4 | 123.48 TFLOPS |
| Internal AUTO ON, display x16 | 122.19 TFLOPS |

These are medians of three runs per card. The earlier x4 baseline was not a controlled stock boot without USB; it came from a boot judged to have restarted before Windows after an unlock attempt. There is no x16 pre-unlock baseline, so no x16 uplift is claimed. Recent x16 testing retained user applications; older OFF comparisons also differ in driver. These are not gaming/LLM gains or head-to-head advantages over another unlocker.

Earlier separate USB OFF/ON paths have dual3090 unlock and automatic Windows-entry evidence. Internal AUTO ON has unlock, Windows return and same-boot measurements, but automatic return for that particular run was not separately confirmed. Fresh physical installation/boot of the new USB AUTO package and latest installer EXEs, and internal AUTO OFF execution, remain untested. [VALIDATION.md](VALIDATION.md) is the authoritative scope.

## League of Legends and Riot Vanguard

**Successful GPU unlocking does not establish League compatibility.** Testing encountered `VAN: STATUS_SB_POLICY` and `VAN: RESTRICTION: 3` (Boot device verification failure). Briefly entering a game is not proof of sustained compatibility. The internal cause of every error was not established; USB boot alone is not a proven explanation.

Riot's `VAN: STATUS_SB_POLICY` guidance says Secure Boot keys may need resetting even when Secure Boot is enabled. [Official Riot guidance](https://support.riotgames.com/en-us/riot/performance/error-van-status-sb-policy/)

- Firmware accepting a self-signed EFI does not guarantee Vanguard accepts an enrolled custom key or the resulting boot policy.
- Skipping U or returning through Boot Override leaves an enrolled certificate in firmware db. Removing USB, uninstalling the internal tool or reinstalling the game does not restore BIOS keys.
- If reliable League access is essential, preserve the working stock configuration. Record exact errors and results from a normal Windows boot, then follow Riot support guidance.
- If key restoration is required, read the [backup/removal/restoration guide](SECURE-BOOT-KEY-RECOVERY.md) and follow the board manufacturer's procedure. Do not replace PK with the application certificate or treat deleting all keys as a simple fix.
- Restoring factory keys may remove trust in this signer and prevent this EFI from running with Secure Boot ON. Re-enrollment may reintroduce the compatibility problem. Switching Secure Boot OFF is not a guaranteed Vanguard solution either.

This warning does not report an account ban. Game access failures and account sanctions are different outcomes.

## Reporting issues and current omissions

Include board/BIOS, GPU models/count, Windows/driver version, USB/internal choice, Secure Boot state, exact error stage and Windows-return method. Do not publish raw serials, GPU UUIDs, MAC addresses, user names, SIDs, BCD, private keys, preparation files or unreviewed raw logs. Share a redacted copy containing only needed fields.

Supported automatic updates, one-click previous-version restoration, unattended every-boot application and automatic sleep-resume reapplication are not provided. They are potential future work, not features in the current download.
